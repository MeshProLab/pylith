# Box-2D 執行流程視覺化圖表

## 🌊 數據流程圖

```
配置文件                                               網格文件                                            程式碼
──────────────────────────────────────────────────    ──────────────────────────────────────────────    ────────────────────────────────────
d:\EASE\pylith\examples\box-2d\pylithapp.cfg     ─────┐    d:\EASE\pylith\examples\box-2d\quad.mesh      ─────┐      d:\EASE\pylith\applications\pylith
d:\EASE\pylith\examples\box-2d\step01_axialdisp.cfg ──┤                                                │      └─> PyLithApp.main()
                       │                       │           │
                       ▼                       ▼           │
                  ┌─────────────────────────────────────────┐
                  │   Pyre Inventory 系統 (配置解析)        │
                  └─────────────────┬───────────────────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         │                          │                          │
         ▼                          ▼                          ▼
    [材料參數]                  [邊界條件]                  [求解設定]
    density=2500                bc_xneg: ux=-2m            solver=nonlinear
    vs=3.0 km/s                 bc_xpos: ux=+2m            formulation=quasistatic
    vp=5.29 km/s                bc_yneg: uy=0m
         │                          │                          │
         └──────────────────────────┼──────────────────────────┘
                                    │
                                    ▼
                  ┌─────────────────────────────────────────┐
                  │      MESHING 階段                       │
                  ├─────────────────────────────────────────┤
                  │ 1. MeshIOAscii.read()                   │
                  │    - 讀取 20 節點, 12 單元              │
                  │    - 解析 4 個邊界群組                  │
                  │ 2. ReverseCuthillMcKee.reorder()        │
                  │    - 優化矩陣稀疏結構                   │
                  │ 3. Distributor.distribute()             │
                  │    - 平行分配 (如果多處理器)            │
                  │ 4. MeshOps.nondimensionalize()          │
                  │    - 座標無量綱化                       │
                  └─────────────────┬───────────────────────┘
                                    │
                                    ▼
                  ┌─────────────────────────────────────────┐
                  │      SETUP 階段                         │
                  ├─────────────────────────────────────────┤
                  │ Problem.preinitialize()                 │
                  │   ├─> Material.preinitialize()          │
                  │   │    └─> 計算彈性模量 (μ, K)          │
                  │   ├─> BC.preinitialize()                │
                  │   │    └─> 設定約束 DOF                 │
                  │   └─> Observer.preinitialize()          │
                  │        └─> 準備輸出管理器               │
                  │                                         │
                  │ Problem.verifyConfiguration()           │
                  │   └─> 驗證 label, DOF, 參數             │
                  │                                         │
                  │ Problem.initialize()                    │
                  │   └─> 分配全域矩陣和向量                │
                  └─────────────────┬───────────────────────┘
                                    │
                                    ▼
                  ┌─────────────────────────────────────────┐
                  │      RUN 階段 (求解)                    │
                  ├─────────────────────────────────────────┤
                  │ TimeDependent.solve()                   │
                  │   │                                     │
                  │   └─> [時間步循環] t=0                  │
                  │        │                                │
                  │        ├─> assembleSystem()             │
                  │        │    ├─> 遍歷所有單元             │
                  │        │    │    ├─> 計算 B 矩陣        │
                  │        │    │    ├─> 計算 D 矩陣        │
                  │        │    │    └─> K_e = B^T D B     │
                  │        │    ├─> 組裝全域 K              │
                  │        │    └─> 套用邊界條件            │
                  │        │                                │
                  │        ├─> solveLinearSystem()          │
                  │        │    └─> PETSc KSPSolve(K,f,u)   │
                  │        │                                │
                  │        ├─> updateSolution()             │
                  │        │    └─> 更新位移場              │
                  │        │                                │
                  │        └─> computeDerivedFields()       │
                  │             ├─> 計算應變 ε = B u        │
                  │             └─> 計算應力 σ = D ε        │
                  └─────────────────┬───────────────────────┘
                                    │
                                    ▼
                  ┌─────────────────────────────────────────┐
                  │      FINALIZE 階段                      │
                  ├─────────────────────────────────────────┤
                  │ Observer.notify()                       │
                  │   └─> DataWriterHDF5.write()            │
                  │        ├─> 寫入網格拓撲                 │
                  │        ├─> 寫入位移場                   │
                  │        ├─> 寫入應力場                   │
                  │        └─> 寫入應變場                   │
                  │                                         │
                  │ Problem.finalize()                      │
                  │   └─> 釋放記憶體和資源                  │
                  └─────────────────┬───────────────────────┘
                                    │
                                    ▼
                               [輸出文件]
                                    │
                  ┌─────────────────┴───────────────────────┐
                  │                                         │
                  ▼                                         ▼
         d:\EASE\pylith\examples\box-2d\output\step01_axialdisp-domain.h5        d:\EASE\pylith\examples\box-2d\output\*.xmf
         ├─ topology/cells                                                       (XDMF 描述)
         ├─ topology/vertices
         ├─ vertex_fields/displacement
         └─ time/


```

---

## 🏗️ 類別結構與責任分配

```
┌────────────────────────────────────────────────────────────┐
│                    PyLithApp                               │
│  責任: 整體流程控制、階段管理                               │
└───────────┬────────────────────────────────────────────────┘
            │
            ├─> mesher: MeshImporter
            │   └─> reader: MeshIOAscii
            │       └─> coordsys: CSCart
            │
            ├─> problem: TimeDependent
            │   │
            │   ├─> solution: Solution
            │   │   └─> subfields: [displacement]
            │   │
            │   ├─> materials: [Elasticity]
            │   │   └─> bulk_rheology: IsotropicLinearElasticity
            │   │       └─> auxiliary_subfields: [density, bulk_modulus, shear_modulus]
            │   │
            │   ├─> bc: [DirichletTimeDependent × 3]
            │   │   ├─> bc_xneg
            │   │   ├─> bc_xpos
            │   │   └─> bc_yneg
            │   │
            │   ├─> scales: QuasistaticElasticity
            │   │   └─> length_scale, time_scale, rigidity_scale
            │   │
            │   └─> observers: [OutputSolnDomain]
            │       └─> writer: DataWriterHDF5
            │
            ├─> metadata: SimulationMetadata
            │
            └─> parameters: DumpParametersJson
```

---

## 🔄 Python ↔ C++ 互動層

```
Python 層                                            SWIG 綁定層                            C++ 層
(d:\EASE\pylith\pylith\)                            (d:\EASE\pylith\modulesrc\)           (d:\EASE\pylith\libsrc\)
──────────────────────────────────────────          ─────────────────────────────────     ──────────────────────────

PyLithApp.main()
(d:\EASE\pylith\pylith\apps\PyLithApp.py)
    │
    └─> mesher.create()
            │
            └─> reader.read()
                    │
                    └─────────────────> MeshIOAscii.read()
                                            │
                                            └─> PETSc DMPlex
                                                    │
                        mesh <─────────────────────┘

problem.initialize()
    │
    └─────────────────────────────────> Problem::initialize()
                                            │
                                            ├─> Material::initialize()
                                            ├─> BC::initialize()
                                            └─> Solution::allocate()
                                                    │
                        initialized <───────────────┘

problem.run()
    │
    └─> TimeDependent.solve()
            │
            └─────────────────────────> TimeDependent::solve()
                                            │
                                            ├─> assembleSystem()
                                            │    └─> Material::integrate()
                                            │
                                            ├─> KSPSolve() [PETSc]
                                            │    └─> LU/GMRES
                                            │
                                            └─> computeDerived()
                                                    │
                        solution <──────────────────┘
```

---

## 🧮 矩陣組裝詳細流程

```
assembleSystem() 函數執行流程:
═══════════════════════════════

1. 初始化全域矩陣和向量
   ┌──────────────────────────────┐
   │ K = zeros(40, 40)  [稀疏]    │
   │ f = zeros(40)                │
   └──────────────────────────────┘

2. 遍歷材料和單元
   For material in materials:
       For cell in material.cells:
           
           a) 獲取單元節點座標
              ┌─────────────────┐
              │ x1, y1          │
              │ x2, y2          │
              │ x3, y3          │
              │ x4, y4          │
              └─────────────────┘
           
           b) 計算形狀函數導數
              ┌─────────────────────────┐
              │ dN/dx, dN/dy            │
              │ (在 Gauss 積分點)        │
              └─────────────────────────┘
           
           c) 構建 B 矩陣 (應變-位移)
              ┌─────────────────────────┐
              │ [dN1/dx    0    ...]    │
              │ [  0    dN1/dy  ...]    │
              │ [dN1/dy dN1/dx  ...]    │
              └─────────────────────────┘
           
           d) 構建 D 矩陣 (彈性)
              對於平面應變:
              ┌─────────────────────────────┐
              │ [K+4μ/3   K-2μ/3    0   ]  │
              │ [K-2μ/3   K+4μ/3    0   ]  │
              │ [  0        0       μ   ]  │
              └─────────────────────────────┘
           
           e) 計算單元剛度矩陣
              K_e = ∫ B^T D B dV
                  = Σ (B^T D B) × |J| × w_gp
              
              [8×8 矩陣]
           
           f) 組裝到全域矩陣
              For i, j in cell.dofs:
                  K[i,j] += K_e[local_i, local_j]

3. 套用邊界條件
   
   For bc in boundary_conditions:
       
       a) bc_xneg (左邊界, ux = -2m)
          ┌────────────────────────────┐
          │ 節點: 0, 1, 2, 3           │
          │ DOF: 0, 2, 4, 6            │
          │                            │
          │ K[0, :] = 0; K[0, 0] = 1   │
          │ f[0] = -2.0                │
          │ (重複對 2, 4, 6)           │
          └────────────────────────────┘
       
       b) bc_xpos (右邊界, ux = +2m)
          ┌────────────────────────────┐
          │ 節點: 15, 16, 17, 18       │
          │ DOF: 30, 32, 34, 36        │
          │                            │
          │ K[30,:] = 0; K[30,30] = 1  │
          │ f[30] = +2.0               │
          │ (重複對 32, 34, 36)        │
          └────────────────────────────┘
       
       c) bc_yneg (底部, uy = 0m)
          ┌────────────────────────────┐
          │ 節點: 0, 5, 10             │
          │ DOF: 1, 11, 21             │
          │                            │
          │ K[1, :] = 0; K[1, 1] = 1   │
          │ f[1] = 0.0                 │
          │ (重複對 11, 21)            │
          └────────────────────────────┘

4. 最終系統
   ┌──────────────────────────────┐
   │ K: 40×40 對稱稀疏矩陣         │
   │    約 600 個非零元素          │
   │                              │
   │ f: 40×1 向量                 │
   │    12 個邊界條件值            │
   │    28 個零 (內部節點)         │
   └──────────────────────────────┘

5. 求解 K u = f
   ┌──────────────────────────────┐
   │ 使用 PETSc KSP 求解器         │
   │ - 預條件: LU                 │
   │ - 方法: 直接法                │
   │ - 收斂: ||r|| < 1e-10        │
   └──────────────────────────────┘

6. 結果: u (40×1)
   ┌──────────────────────────────┐
   │ u[0] = -2.0  (指定)           │
   │ u[1] =  0.0  (指定)           │
   │ u[2] = -2.0  (指定)           │
   │ u[3] = ?     (求解)           │
   │ ...                          │
   │ u[30] = +2.0 (指定)           │
   └──────────────────────────────┘
```

---

## 📊 記憶體使用估算

對於 box-2d step01:

```
項目                          大小              說明
────────────────────────────────────────────────────
網格頂點座標                  20×2×8 = 320 B    double
網格單元連接                  12×4×4 = 192 B    int
解向量 u                      40×8 = 320 B      double
剛度矩陣 K (稀疏)            ~600×8 = 4.8 KB   CSR 格式
力向量 f                      40×8 = 320 B      double
材料參數場                    ~100 B            per cell
────────────────────────────────────────────────────
總計 (約)                     ~10 KB            (極小問題)

實際問題 (10000 節點):
────────────────────────────────────────────────────
解向量                        20000×8 = 160 KB
剛度矩陣                      ~150000×8 = 1.2 MB
總計                          ~10-20 MB
```

---

## ⏱️ 性能分析

### 各階段 CPU 時間 (典型)

```
階段             時間 (秒)    百分比    主要操作
──────────────────────────────────────────────────
配置解析         0.1          2%       Python dict 操作
網格讀取         0.2          4%       文件 I/O, 解析
網格重排         0.1          2%       圖算法
初始化           0.3          6%       記憶體分配
矩陣組裝         1.5          30%      循環, 數值積分
邊界條件套用     0.3          6%       矩陣修改
線性求解         2.0          40%      LU 分解, 回代
導出場計算       0.3          6%       B*u, D*ε
輸出寫入         0.2          4%       HDF5 寫入
──────────────────────────────────────────────────
總計             5.0          100%
```

### 可擴展性

```
節點數       單元數      DOF      求解時間    記憶體
────────────────────────────────────────────────
20          12          40       0.01s      10KB
200         180         400      0.1s       1MB
2000        1800        4000     1s         100MB
20000       18000       40000    20s        1GB
200000      180000      400000   ?          ?
```

---

## 🎯 關鍵決策點

### 1. 為什麼使用非線性求解器求解線性問題?

```python
# 在 d:\EASE\pylith\pylith\problems\Problem.py 中
solverChoice = "nonlinear"  # 預設
```

**原因**:
- 驗證 Jacobian 正確性
- 殘差應該在第一次迭代就收斂
- 如果需要多次迭代 → 配置有誤

### 2. 為什麼需要網格重排?

```python
# 在 d:\EASE\pylith\pylith\topology\MeshImporter.py 中
ordering = ReverseCuthillMcKee()
ordering.reorder(mesh)
```

**原因**:
- 減少矩陣帶寬
- 改善快取局部性
- 加速矩陣分解和求解
- 對大型問題影響顯著

### 3. 為什麼要無量綱化?

```python
# 在 d:\EASE\pylith\pylith\topology\MeshImporter.py 中
MeshOps_nondimensionalize(mesh, problem.scales)
```

**原因**:
- 改善數值條件數
- 避免浮點精度問題
- 平衡不同物理量的尺度
- 例如: 長度 km → 1, 時間 year → 1

---

## 🔬 調試和檢查點

### 啟用詳細日誌

```cfg
[pylithapp.journal.info]
pylithapp = 1
timedependent = 1
solution = 1
meshioascii = 1
petscoptions = 1

[pylithapp.journal.debug]
pylithapp = 1
problem = 1
```

### 檢查點位置

1. **網格讀取後**: 檢查節點數、單元數
2. **初始化後**: 檢查 DOF 總數、約束數
3. **組裝後**: 檢查矩陣非零元素數
4. **求解後**: 檢查殘差、迭代次數
5. **輸出前**: 檢查解的範圍

### 常見問題排查

```
問題                          檢查                    工具
────────────────────────────────────────────────────────
網格無法讀取                  文件路徑、格式           ls, cat
邊界條件未套用                label 名稱              grep
求解不收斂                    矩陣條件數、BC          PETSc -ksp_monitor
輸出文件為空                  observer 配置           h5ls
結果不合理                    單位、尺度              ParaView
```

---

## 🎓 學習路徑建議

### 初學者

1. **運行並視覺化**
   ```bash
   cd d:\EASE\pylith\examples\box-2d
   pylith step01_axialdisp.cfg
   paraview d:\EASE\pylith\examples\box-2d\output\step01_axialdisp-domain.h5
   ```

2. **修改參數**
   - 改變邊界條件值
   - 修改材料屬性
   - 使用三角形網格 (tri.mesh)

### 進階使用者

3. **理解組裝過程**
   - 閱讀 `d:\EASE\pylith\libsrc\pylith\materials\Elasticity.cc`
   - 追蹤 `integrateResidual()` 函數

4. **優化求解器**
   - 測試不同預條件器
   - 調整收斂容差
   - 啟用 PETSc 監控

### 開發者

5. **擴展功能**
   - 添加新的本構模型 (在 `d:\EASE\pylith\libsrc\pylith\materials\`)
   - 實現自訂邊界條件 (在 `d:\EASE\pylith\libsrc\pylith\bc\`)
   - 貢獻到 GitHub 倉庫 (https://github.com/geodynamics/pylith)

---

## 📚 相關文件

- **用戶手冊**: https://pylith.readthedocs.io/
- **API 文檔**: `d:\EASE\pylith\docs\` 目錄
- **範例**: `d:\EASE\pylith\examples\` 目錄
- **開發指南**: `d:\EASE\pylith\developer\` 目錄
- **原始碼倉庫**: https://github.com/geodynamics/pylith

---

**最後更新**: 2025年12月8日
