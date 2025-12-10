# Box-2D 專案完整執行流程分析

## 📌 執行命令
```bash
cd d:\EASE\pylith\examples\box-2d
pylith step01_axialdisp.cfg
```

**完整命令**:
```bash
d:\EASE\pylith\applications\pylith d:\EASE\pylith\examples\box-2d\step01_axialdisp.cfg
```

---

## 🔄 完整執行流程

### 1️⃣ **啟動階段** (`d:\EASE\pylith\applications\pylith`)

**檔案**: `d:\EASE\pylith\applications\pylith` (第 1-50 行)

```python
#!/usr/bin/env nemesis
if __name__ == "__main__":
    from pylith.apps.PyLithApp import PyLithApp
    from pythia.pyre.applications import start
    start(applicationClass=PyLithApp)
```

**關鍵動作**:
- 使用 `nemesis` Python 解釋器啟動
- 匯入 PyLithApp 主類別 (位於 `d:\EASE\pylith\pylith\apps\PyLithApp.py`)
- 呼叫 Pyre 框架的 `start()` 函數

---

### 2️⃣ **應用程式初始化** (`d:\EASE\pylith\pylith\apps\PyLithApp.py`)

#### **主要方法**: `PyLithApp.main()` (第 65-130 行)

```python
def main(self, *args, **kwds):
    # 1. 輸出參數和版本資訊
    self.parameters.write(self)
    
    # 2. 設定日誌系統
    self._setupLogging()
    
    # 3. 建立網格 (Meshing 階段)
    self._eventLogger.stagePush("Meshing")
    mesh = self.mesher.create(self.problem, interfaces)
    self._eventLogger.stagePop()
    
    # 4. 設定問題 (Setup 階段)
    self._eventLogger.stagePush("Setup")
    self.problem.preinitialize(mesh)
    self.problem.verifyConfiguration()
    self.problem.initialize()
    self._eventLogger.stagePop()
    
    # 5. 執行求解 (Run 階段)
    self._eventLogger.stagePush("Run")
    self.problem.run(self)
    self._eventLogger.stagePop()
    
    # 6. 清理資源 (Finalize 階段)
    self._eventLogger.stagePush("Finalize")
    self.problem.finalize()
    self._eventLogger.stagePop()
```

**關鍵成員變量**:
- `mesher`: `MeshImporter` - 網格生成器
- `problem`: `TimeDependent` - 問題類型
- `metadata`: 模擬元數據
- `parameters`: 參數輸出管理器

---

### 3️⃣ **配置文件解析**

#### **讀取順序**:
1. **`d:\EASE\pylith\examples\box-2d\pylithapp.cfg`** - 基礎配置
2. **`d:\EASE\pylith\examples\box-2d\step01_axialdisp.cfg`** - 步驟專屬配置

#### **Pyre Inventory 系統**:
```python
# 從 d:\EASE\pylith\examples\box-2d\pylithapp.cfg 讀取
[pylithapp.mesh_generator]
reader = pylith.meshio.MeshIOAscii
reader.filename = quad.mesh  # 完整路徑: d:\EASE\pylith\examples\box-2d\quad.mesh

[pylithapp.problem]
materials = [elastic]

[pylithapp.problem.materials.elastic]
db_auxiliary_field = spatialdata.spatialdb.UniformDB
db_auxiliary_field.values = [density, vs, vp]
db_auxiliary_field.data = [2500*kg/m**3, 3.0*km/s, 5.2915026*km/s]

# 從 d:\EASE\pylith\examples\box-2d\step01_axialdisp.cfg 讀取
[pylithapp.problem]
bc = [bc_xneg, bc_xpos, bc_yneg]
defaults.name = step01_axialdisp

[pylithapp.problem.bc.bc_xpos]
constrained_dof = [0]
label = boundary_xpos
db_auxiliary_field.data = [+2.0*m, 0*m]
```

---

### 4️⃣ **網格建立階段** (Meshing)

#### **類別**: `MeshImporter.create()` 
**檔案位置**: `d:\EASE\pylith\pylith\topology\MeshImporter.py` (第 72-134 行)

```python
def create(self, problem, faults=None):
    # 1. 讀取網格檔案
    mesh = self.reader.read(self.checkTopology)
    
    # 2. 重新排序 (優化求解效率)
    if self.reorderMesh:
        ordering = ReverseCuthillMcKee()
        ordering.reorder(mesh)
    
    # 3. 調整拓撲 (處理斷層等)
    self._adjustTopology(mesh, faults, problem)
    
    # 4. 分配網格到處理器 (平行計算)
    if comm.size > 1:
        mesh = self.distributor.distribute(mesh, problem)
    
    # 5. 網格精化 (如果需要)
    newMesh = self.refiner.refine(mesh)
    
    # 6. 無量綱化座標
    MeshOps_nondimensionalize(newMesh, problem.scales)
    
    return newMesh
```

#### **網格讀取器**: `MeshIOAscii.read()`
**類別位置**: `d:\EASE\pylith\pylith\meshio\MeshIOAscii.py`

**讀取 `d:\EASE\pylith\examples\box-2d\quad.mesh`**:
```
mesh = {
  dimension = 2
  vertices = { count = 20, coordinates = {...} }
  cells = { count = 12, num-corners = 4, simplices = {...} }
  face-group = { name = boundary_xneg, ... }
  face-group = { name = boundary_yneg, ... }
  face-group = { name = boundary_xpos, ... }
  face-group = { name = boundary_ypos, ... }
}
```

**網格結構**:
- **20 個節點**: 座標從 (-6km, -16km) 到 (+6km, 0km)
- **12 個四邊形單元**: 每個有 4 個角點
- **4 個邊界群組**: 用於套用邊界條件

---

### 5️⃣ **問題設定階段** (Setup)

#### **5.1 預初始化** - `Problem.preinitialize()`
**檔案位置**: `d:\EASE\pylith\pylith\problems\Problem.py` (第 138-195 行)

```python
def preinitialize(self, mesh):
    # 設定識別符
    ModuleProblem.setIdentifier(self, self.aliases[-1])
    
    # 設定公式類型 (quasistatic/dynamic)
    ModuleProblem.setFormulation(self, formulationType)
    
    # 設定求解器類型 (linear/nonlinear)
    ModuleProblem.setSolverType(self, ModuleProblem.NONLINEAR)
    
    # 設定標度用於無量綱化
    ModuleProblem.setScales(self, self.scales)
    
    # 設定解場
    self.solution.preinitialize(self, mesh)
    ModuleProblem.setSolution(self, self.solution.field)
    
    # 預初始化材料
    for material in self.materials.components():
        material.preinitialize(self)
    ModuleProblem.setMaterials(self, self.materials.components())
    
    # 預初始化邊界條件
    for bc in self.bc.components():
        bc.preinitialize(self)
    ModuleProblem.setBoundaryConditions(self, self.bc.components())
    
    # 註冊觀察器 (輸出管理)
    for observer in self.observers.components():
        observer.preinitialize(self)
        ModuleProblem.registerObserver(self, observer)
    
    # C++ 層級的預初始化
    ModuleProblem.preinitialize(self, mesh)
```

#### **5.2 材料初始化** - `Elasticity.preinitialize()`
**檔案位置**: `d:\EASE\pylith\pylith\materials\Elasticity.py`

```python
def preinitialize(self, problem):
    # 初始化本構模型 (IsotropicLinearElasticity)
    self.rheology.preinitialize(problem)
    
    # 添加輔助場 (密度、剪切模量、體積模量)
    self.rheology.addAuxiliarySubfields(self, problem)
    
    # 設定是否使用體力
    ModuleElasticity.useBodyForce(self, self.useBodyForce)
```

**材料參數計算**:
- 輸入: density = 2500 kg/m³, vs = 3.0 km/s, vp = 5.2915026 km/s
- 計算: 
  - 剪切模量 μ = ρ × vs²
  - 體積模量 K = ρ × vp² - (4/3) × μ

#### **5.3 邊界條件初始化** - `DirichletTimeDependent.preinitialize()`
**檔案位置**: `d:\EASE\pylith\pylith\bc\DirichletTimeDependent.py`

```python
def preinitialize(self, problem):
    # 設定約束的自由度
    ModuleDirichletTimeDependent.setConstrainedDOF(
        self, numpy.array(self.constrainedDOF, dtype=numpy.intc))
    
    # 設定時間相依性
    ModuleDirichletTimeDependent.useInitial(self, self.useInitial)
    ModuleDirichletTimeDependent.useRate(self, self.useRate)
    ModuleDirichletTimeDependent.useTimeHistory(self, self.useTimeHistory)
```

**Step01 的邊界條件**:
1. **bc_xneg**: constrained_dof=[0], value=-2.0m (左邊界向左)
2. **bc_xpos**: constrained_dof=[0], value=+2.0m (右邊界向右)
3. **bc_yneg**: constrained_dof=[1], value=0m (底部固定)

#### **5.4 驗證配置** - `Problem.verifyConfiguration()`

檢查:
- 邊界條件的 label 是否存在於網格中
- 約束的自由度是否在有效範圍內
- 材料參數是否合理

#### **5.5 初始化** - `Problem.initialize()`

```python
def initialize(self):
    # C++ 層級完整初始化
    ModuleProblem.initialize(self)
```

在 C++ 層級:
- 組裝全域剛度矩陣結構 (稀疏矩陣模式)
- 分配記憶體
- 設定 PETSc 求解器選項

---

### 6️⃣ **求解階段** (Run)

#### **類別**: `TimeDependent.run()`
**檔案位置**: `d:\EASE\pylith\pylith\problems\TimeDependent.py` (第 156-161 行)

```python
def run(self, app):
    """Solve time dependent problem."""
    from pylith.mpi.Communicator import mpi_is_root
    
    if mpi_is_root():
        self._info.log("Solving problem.")
    
    # 呼叫 C++ 層級求解器
    ModuleTimeDependent.solve(self)
```

#### **C++ 層級求解流程**
**C++ 原始碼位置**: `d:\EASE\pylith\libsrc\pylith\problems\`

**對於靜態問題 (Step01)**:

1. **時間步循環** (雖然只有一步):
   ```cpp
   for (t = startTime; t <= endTime; t += dt) {
       // 組裝系統
       assembleSystem();
       
       // 求解
       solveLinearSystem();
       
       // 更新解
       updateSolution();
       
       // 通知觀察器
       notifyObservers();
   }
   ```

2. **組裝系統** `assembleSystem()`:
   ```cpp
   // 初始化矩陣和向量
   K = 0;  // 剛度矩陣
   f = 0;  // 力向量
   
   // 遍歷所有材料 (單元積分)
   for (material : materials) {
       for (cell : material.cells) {
           // 計算單元剛度矩陣
           K_e = computeCellStiffness(cell);
           
           // 組裝到全域矩陣
           K.assemble(K_e, cell.dofs);
       }
   }
   
   // 套用邊界條件
   for (bc : boundaryConditions) {
       applyBC(K, f, bc);
   }
   ```

3. **單元剛度矩陣計算**:
   $$K_e = \int_{\Omega_e} B^T D B \, dV$$
   
   其中:
   - $B$: 應變-位移矩陣
   - $D$: 材料彈性矩陣 (從彈性模量計算)
   - $\Omega_e$: 單元域

4. **套用 Dirichlet 邊界條件**:
   ```cpp
   // 對於每個約束的 DOF i:
   K[i,:] = 0;      // 清除該行
   K[i,i] = 1;      // 對角線設為 1
   f[i] = u_prescribed[i];  // 右端項設為指定值
   ```

5. **求解線性系統** `solveLinearSystem()`:
   $$K u = f$$
   
   使用 PETSc 求解器:
   ```cpp
   KSPSolve(ksp, f, u);  // GMRES, CG, 或直接法
   ```

6. **計算導出場** (應力、應變):
   ```cpp
   for (cell : cells) {
       // 從位移計算應變
       strain = B * u_cell;
       
       // 從應變計算應力
       stress = D * strain;
   }
   ```

---

### 7️⃣ **輸出階段** (Finalize)

#### **觀察器通知**: `notifyObservers()`

**輸出管理器**: `OutputSolnDomain` (預設)

```python
# 輸出設定 (自動生成)
d:\EASE\pylith\examples\box-2d\output\
  └── step01_axialdisp-domain.h5     # HDF5 主文件
  └── step01_axialdisp-domain.xmf    # XDMF 描述文件 (可選)
```

**完整輸出路徑**:
- `d:\EASE\pylith\examples\box-2d\output\step01_axialdisp-domain.h5`
- `d:\EASE\pylith\examples\box-2d\output\step01_axialdisp-domain.xmf`

#### **HDF5 文件結構**:
```
step01_axialdisp-domain.h5
├── topology/
│   ├── cells [12 x 4]           # 單元連接
│   └── vertices [20 x 2]        # 頂點座標
├── vertex_fields/
│   └── displacement [20 x 2]    # 位移場
└── time/
    └── time [1]                 # 時間值
```

#### **清理**: `Problem.finalize()`

```python
def finalize(self):
    # 關閉輸出文件
    # 釋放 PETSc 記憶體
    # 清理網格結構
```

---

## 🔢 數值細節

### 自由度統計
- **節點數**: 20
- **每節點自由度**: 2 (ux, uy)
- **總自由度**: 40
- **約束自由度**: 12 (4個左邊界 + 4個右邊界 + 4個底部邊界)
- **未知自由度**: 28

### 矩陣結構
- **剛度矩陣 K**: 40×40 稀疏矩陣
- **非零元素**: ~600 (取決於網格連接)
- **對稱正定**: 是 (對於彈性問題)

### 求解器配置
- **求解器**: SNES (非線性) → KSP (線性)
- **預條件器**: LU (小問題) 或 ILU/ASM (大問題)
- **收斂準則**: 殘差 < 1e-10

---

## 📊 執行時間分配 (典型)

| 階段 | 時間佔比 | 主要操作 |
|------|---------|---------|
| Meshing | 5% | 讀取、排序、分配網格 |
| Setup | 10% | 初始化場、分配記憶體 |
| Run | 80% | 組裝矩陣、求解系統 |
| Finalize | 5% | 寫入輸出、清理 |

---

## 🎯 關鍵類別繼承關係

```
PyLithApp (d:\EASE\pylith\pylith\apps\PyLithApp.py)
└── PetscApplication
    └── Application (Pyre 框架)

TimeDependent (d:\EASE\pylith\pylith\problems\TimeDependent.py)
├── Problem (Python)
└── ModuleTimeDependent (C++ SWIG 綁定 - d:\EASE\pylith\modulesrc\problems\)

Elasticity (d:\EASE\pylith\pylith\materials\Elasticity.py)
├── Material (Python)
└── ModuleElasticity (C++ SWIG 綁定 - d:\EASE\pylith\modulesrc\materials\)

DirichletTimeDependent (d:\EASE\pylith\pylith\bc\DirichletTimeDependent.py)
├── BoundaryCondition (Python)
└── ModuleDirichletTimeDependent (C++ SWIG 綁定 - d:\EASE\pylith\modulesrc\bc\)
```

---

## 🔍 Python-C++ 互動機制

### SWIG 綁定
在 `d:\EASE\pylith\modulesrc\` 目錄中，每個 Python 模組都有對應的 C++ 綁定:

```cpp
// d:\EASE\pylith\modulesrc\problems\TimeDependent.i (SWIG 介面文件)
%module TimeDependent
%include "pylith/problems/TimeDependent.hh"  // 引用 d:\EASE\pylith\libsrc\pylith\problems\TimeDependent.hh

// 生成 Python 可呼叫的包裝器
```

### 呼叫流程
```
Python: problem.run()
  → Python: ModuleTimeDependent.solve(self)
    → SWIG: PyObject_CallMethod()
      → C++: pylith::problems::TimeDependent::solve()
        → PETSc: KSPSolve()
```

---

## 🧪 驗證問題設定

### 解析解 (用於驗證)
對於均勻材料的軸向拉伸:

$$u_x(x) = \frac{F}{EA} \cdot x + C$$

其中:
- 左邊界: $u_x(-6\text{km}) = -2\text{m}$
- 右邊界: $u_x(+6\text{km}) = +2\text{m}$

預期應變:
$$\epsilon_{xx} = \frac{\Delta u_x}{\Delta x} = \frac{4\text{m}}{12\text{km}} = 3.33 \times 10^{-4}$$

---

## 📝 總結

**Box-2D Step01 執行流程精華**:

1. **啟動**: `pylith` → `PyLithApp.main()`
2. **讀取配置**: Pyre inventory 系統解析 `.cfg` 文件
3. **建立網格**: `MeshIOAscii` 讀取 `quad.mesh`
4. **初始化**:
   - 材料: 彈性參數
   - 邊界條件: 3 個 Dirichlet BC
   - 解場: 位移向量
5. **求解**: 組裝並求解 $K u = f$
6. **輸出**: HDF5 格式儲存結果
7. **完成**: 清理資源

整個過程透過 Python 高階邏輯控制，C++ 執行密集計算，PETSc 提供數值求解器，形成高效的科學計算框架。
