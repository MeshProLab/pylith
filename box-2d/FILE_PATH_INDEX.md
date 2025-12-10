# Box-2D 專案完整路徑索引

本文件列出 Box-2D 專案中所有關鍵文件和目錄的**完整絕對路徑**。

---

## 📂 專案根目錄

```
d:\EASE\pylith\
```

---

## 🚀 執行入口

### 主執行檔
```
d:\EASE\pylith\applications\pylith
```

**執行命令**:
```bash
cd d:\EASE\pylith\examples\box-2d
d:\EASE\pylith\applications\pylith d:\EASE\pylith\examples\box-2d\step01_axialdisp.cfg
```

或簡化版（假設 pylith 在 PATH 中）:
```bash
cd d:\EASE\pylith\examples\box-2d
pylith step01_axialdisp.cfg
```

---

## 📄 Box-2D 範例文件

### 配置文件
```
d:\EASE\pylith\examples\box-2d\pylithapp.cfg              # 基礎配置
d:\EASE\pylith\examples\box-2d\step01_axialdisp.cfg      # Step 1: 軸向位移
d:\EASE\pylith\examples\box-2d\step02_sheardisp.cfg      # Step 2: 剪切位移
d:\EASE\pylith\examples\box-2d\step03_sheardisptract.cfg # Step 3: 剪切+牽引力
d:\EASE\pylith\examples\box-2d\step04_sheardispic.cfg    # Step 4: 初始條件
d:\EASE\pylith\examples\box-2d\step05_sheardisptractrate.cfg # Step 5: 時間相依
```

### 網格文件
```
d:\EASE\pylith\examples\box-2d\quad.mesh                  # 四邊形網格
d:\EASE\pylith\examples\box-2d\tri.mesh                   # 三角形網格
```

### 空間數據庫文件
```
d:\EASE\pylith\examples\box-2d\sheardisp_bc_xneg.spatialdb
d:\EASE\pylith\examples\box-2d\sheardisp_bc_xpos.spatialdb
d:\EASE\pylith\examples\box-2d\sheardisp_bc_yneg.spatialdb
d:\EASE\pylith\examples\box-2d\sheardisp_bc_ypos.spatialdb
d:\EASE\pylith\examples\box-2d\sheardisp_ic.spatialdb
d:\EASE\pylith\examples\box-2d\sheardisprate_bc_xneg.spatialdb
d:\EASE\pylith\examples\box-2d\sheardisprate_bc_xpos.spatialdb
```

### 文檔
```
d:\EASE\pylith\examples\box-2d\README.md                  # 範例說明
d:\EASE\pylith\examples\box-2d\EXECUTION_FLOW_ANALYSIS.md # 執行流程分析（本項目創建）
d:\EASE\pylith\examples\box-2d\EXECUTION_FLOW_DIAGRAM.md  # 執行流程圖表（本項目創建）
d:\EASE\pylith\examples\box-2d\FILE_PATH_INDEX.md         # 本文件
```

### 輸出目錄
```
d:\EASE\pylith\examples\box-2d\output\                    # 輸出目錄（執行時自動創建）
d:\EASE\pylith\examples\box-2d\output\step01_axialdisp-domain.h5
d:\EASE\pylith\examples\box-2d\output\step01_axialdisp-domain.xmf
```

---

## 🐍 Python 源碼層

### 應用程式入口
```
d:\EASE\pylith\pylith\apps\PyLithApp.py                   # 主應用程式類別
d:\EASE\pylith\pylith\apps\PetscApplication.py            # PETSc 應用程式基類
d:\EASE\pylith\pylith\apps\__init__.py
```

### 問題定義
```
d:\EASE\pylith\pylith\problems\Problem.py                 # 問題基類
d:\EASE\pylith\pylith\problems\TimeDependent.py           # 時間相依問題
d:\EASE\pylith\pylith\problems\Solution.py                # 解場定義
d:\EASE\pylith\pylith\problems\ProblemDefaults.py         # 預設設定
d:\EASE\pylith\pylith\problems\InitialCondition.py        # 初始條件
d:\EASE\pylith\pylith\problems\InitialConditionDomain.py
d:\EASE\pylith\pylith\problems\ProgressMonitor.py
d:\EASE\pylith\pylith\problems\ProgressMonitorTime.py
```

### 材料模型
```
d:\EASE\pylith\pylith\materials\Material.py               # 材料基類
d:\EASE\pylith\pylith\materials\Elasticity.py             # 彈性材料
d:\EASE\pylith\pylith\materials\IsotropicLinearElasticity.py # 各向同性線彈性
d:\EASE\pylith\pylith\materials\AuxSubfieldsElasticity.py
d:\EASE\pylith\pylith\materials\DerivedSubfieldsElasticity.py
```

### 邊界條件
```
d:\EASE\pylith\pylith\bc\BoundaryCondition.py             # 邊界條件基類
d:\EASE\pylith\pylith\bc\DirichletTimeDependent.py        # 時間相依 Dirichlet BC
d:\EASE\pylith\pylith\bc\NeumannTimeDependent.py          # 時間相依 Neumann BC
d:\EASE\pylith\pylith\bc\AuxSubfieldsTimeDependent.py
d:\EASE\pylith\pylith\bc\ZeroDB.py                         # 零值數據庫
```

### 網格處理
```
d:\EASE\pylith\pylith\topology\MeshGenerator.py           # 網格生成器基類
d:\EASE\pylith\pylith\topology\MeshImporter.py            # 網格導入器
d:\EASE\pylith\pylith\topology\Distributor.py             # 網格分配器
d:\EASE\pylith\pylith\topology\MeshRefiner.py             # 網格細化器
d:\EASE\pylith\pylith\topology\ReverseCuthillMcKee.py     # 網格重排算法
```

### 網格 I/O
```
d:\EASE\pylith\pylith\meshio\MeshIOObj.py                 # 網格 I/O 基類
d:\EASE\pylith\pylith\meshio\MeshIOAscii.py               # ASCII 格式讀寫器
d:\EASE\pylith\pylith\meshio\MeshIOCubit.py               # Cubit 格式讀寫器
d:\EASE\pylith\pylith\meshio\DataWriter.py                # 數據寫入器基類
d:\EASE\pylith\pylith\meshio\DataWriterHDF5.py            # HDF5 寫入器
d:\EASE\pylith\pylith\meshio\OutputSolnDomain.py          # 域解輸出
```

### 工具類
```
d:\EASE\pylith\pylith\utils\PetscComponent.py             # PETSc 組件基類
d:\EASE\pylith\pylith\utils\SimulationMetadata.py         # 模擬元數據
d:\EASE\pylith\pylith\utils\DumpParametersJson.py         # 參數輸出
d:\EASE\pylith\pylith\utils\CollectVersionInfo.py         # 版本信息
d:\EASE\pylith\pylith\utils\EventLogger.py                # 事件日誌
d:\EASE\pylith\pylith\utils\profiling.py                  # 性能分析
```

### 標度（無量綱化）
```
d:\EASE\pylith\pylith\scales\Nondimensional.py
d:\EASE\pylith\pylith\scales\QuasistaticElasticity.py
```

### MPI 通信
```
d:\EASE\pylith\pylith\mpi\Communicator.py
```

---

## 🔧 C++ 源碼層

### 核心庫源碼
```
d:\EASE\pylith\libsrc\pylith\                             # C++ 源碼根目錄
d:\EASE\pylith\libsrc\pylith\problems\                    # 問題求解器實現
d:\EASE\pylith\libsrc\pylith\problems\TimeDependent.hh
d:\EASE\pylith\libsrc\pylith\problems\TimeDependent.cc
d:\EASE\pylith\libsrc\pylith\problems\Problem.hh
d:\EASE\pylith\libsrc\pylith\problems\Problem.cc

d:\EASE\pylith\libsrc\pylith\materials\                   # 材料模型實現
d:\EASE\pylith\libsrc\pylith\materials\Elasticity.hh
d:\EASE\pylith\libsrc\pylith\materials\Elasticity.cc
d:\EASE\pylith\libsrc\pylith\materials\Material.hh
d:\EASE\pylith\libsrc\pylith\materials\Material.cc

d:\EASE\pylith\libsrc\pylith\bc\                          # 邊界條件實現
d:\EASE\pylith\libsrc\pylith\bc\DirichletTimeDependent.hh
d:\EASE\pylith\libsrc\pylith\bc\DirichletTimeDependent.cc
d:\EASE\pylith\libsrc\pylith\bc\BoundaryCondition.hh
d:\EASE\pylith\libsrc\pylith\bc\BoundaryCondition.cc

d:\EASE\pylith\libsrc\pylith\topology\                    # 拓撲結構
d:\EASE\pylith\libsrc\pylith\meshio\                      # 網格 I/O
d:\EASE\pylith\libsrc\pylith\feassemble\                  # 有限元組裝
d:\EASE\pylith\libsrc\pylith\utils\                       # 工具類
```

---

## 🔗 SWIG 綁定層

### Python-C++ 綁定接口
```
d:\EASE\pylith\modulesrc\                                 # SWIG 綁定根目錄

d:\EASE\pylith\modulesrc\problems\                        # 問題模組綁定
d:\EASE\pylith\modulesrc\problems\TimeDependent.i
d:\EASE\pylith\modulesrc\problems\Problem.i
d:\EASE\pylith\modulesrc\problems\module.am
d:\EASE\pylith\modulesrc\problems\Makefile.am

d:\EASE\pylith\modulesrc\materials\                       # 材料模組綁定
d:\EASE\pylith\modulesrc\materials\Elasticity.i
d:\EASE\pylith\modulesrc\materials\Material.i

d:\EASE\pylith\modulesrc\bc\                              # 邊界條件模組綁定
d:\EASE\pylith\modulesrc\bc\DirichletTimeDependent.i
d:\EASE\pylith\modulesrc\bc\BoundaryCondition.i

d:\EASE\pylith\modulesrc\topology\                        # 拓撲模組綁定
d:\EASE\pylith\modulesrc\meshio\                          # 網格 I/O 模組綁定
d:\EASE\pylith\modulesrc\feassemble\                      # 有限元組裝模組綁定
d:\EASE\pylith\modulesrc\utils\                           # 工具模組綁定
```

---

## 📚 文檔

### 用戶文檔
```
d:\EASE\pylith\docs\                                      # 文檔根目錄
d:\EASE\pylith\docs\index.md                              # 文檔首頁
d:\EASE\pylith\docs\conf.py                               # Sphinx 配置
d:\EASE\pylith\docs\user\                                 # 用戶手冊
d:\EASE\pylith\docs\developer\                            # 開發者指南
d:\EASE\pylith\docs\references.bib                        # 參考文獻
```

### 範例文檔
```
d:\EASE\pylith\examples\README.md                         # 範例總覽
d:\EASE\pylith\examples\box-2d\README.md                  # Box-2D 說明
d:\EASE\pylith\examples\box-3d\README.md
d:\EASE\pylith\examples\strikeslip-2d\README.md
d:\EASE\pylith\examples\subduction-2d\README.md
d:\EASE\pylith\examples\subduction-3d\README.md
```

---

## 🔨 構建系統

### Autotools 配置
```
d:\EASE\pylith\configure.ac                               # Autoconf 配置
d:\EASE\pylith\Makefile.am                                # Automake 主文件
d:\EASE\pylith\libsrc\Makefile.am                         # C++ 庫構建
d:\EASE\pylith\modulesrc\Makefile.am                      # SWIG 模組構建
d:\EASE\pylith\pylith\Makefile.am                         # Python 包構建
d:\EASE\pylith\examples\Makefile.am                       # 範例構建
```

### M4 宏
```
d:\EASE\pylith\m4\                                        # Autoconf M4 宏目錄
d:\EASE\pylith\m4\cit_petsc.m4                            # PETSc 檢測
d:\EASE\pylith\m4\cit_python.m4                           # Python 檢測
d:\EASE\pylith\m4\cit_hdf5.m4                             # HDF5 檢測
d:\EASE\pylith\m4\cit_mpi.m4                              # MPI 檢測
```

---

## 🧪 測試

### 測試套件
```
d:\EASE\pylith\tests\                                     # 測試根目錄
d:\EASE\pylith\tests\libtests\                            # C++ 單元測試
d:\EASE\pylith\tests\pytests\                             # Python 單元測試
d:\EASE\pylith\tests\mmstests\                            # 方法驗證測試
d:\EASE\pylith\tests\fullscale\                           # 全尺度測試
```

---

## 📦 其他重要文件

### 根目錄文件
```
d:\EASE\pylith\README.md                                  # 專案說明
d:\EASE\pylith\LICENSE.md                                 # 授權條款
d:\EASE\pylith\INSTALL                                    # 安裝說明
d:\EASE\pylith\AUTHORS                                    # 作者列表
d:\EASE\pylith\CHANGES.md                                 # 更新日誌
d:\EASE\pylith\NEWS                                       # 新聞公告
d:\EASE\pylith\DEPENDENCIES                               # 依賴說明
d:\EASE\pylith\CITATION.cff                               # 引用格式
d:\EASE\pylith\setup.py                                   # Python 安裝腳本
d:\EASE\pylith\setup.cfg                                  # Python 安裝配置
```

### 開發者工具
```
d:\EASE\pylith\developer\                                 # 開發者工具目錄
d:\EASE\pylith\developer\format_source.py                 # 源碼格式化
d:\EASE\pylith\developer\format_pydocs.py                 # 文檔格式化
d:\EASE\pylith\developer\uncrustify.cfg                   # C++ 格式化配置
d:\EASE\pylith\developer\autopep8.cfg                     # Python 格式化配置
d:\EASE\pylith\developer\headers.txt                      # 文件頭模板
```

### CI/CD
```
d:\EASE\pylith\azure-pipelines.yml                        # Azure Pipelines 配置
d:\EASE\pylith\ci-config\                                 # CI 配置目錄
d:\EASE\pylith\ci-config\run_tests.sh                     # 測試運行腳本
d:\EASE\pylith\ci-config\codecov.yml                      # 代碼覆蓋配置
```

### Docker
```
d:\EASE\pylith\docker\                                    # Docker 配置
d:\EASE\pylith\docker\pylith-testenv                      # 測試環境
d:\EASE\pylith\docker\pylith-docenv                       # 文檔環境
```

---

## 🎯 快速導航

### 我想要...

#### 1. **運行範例**
```bash
cd d:\EASE\pylith\examples\box-2d
pylith step01_axialdisp.cfg
```

#### 2. **查看配置文件**
```bash
notepad d:\EASE\pylith\examples\box-2d\step01_axialdisp.cfg
notepad d:\EASE\pylith\examples\box-2d\pylithapp.cfg
```

#### 3. **查看網格文件**
```bash
notepad d:\EASE\pylith\examples\box-2d\quad.mesh
```

#### 4. **查看輸出結果**
```bash
paraview d:\EASE\pylith\examples\box-2d\output\step01_axialdisp-domain.h5
```

#### 5. **了解 Python 主程式**
```bash
notepad d:\EASE\pylith\pylith\apps\PyLithApp.py
```

#### 6. **了解 C++ 求解器**
```bash
notepad d:\EASE\pylith\libsrc\pylith\problems\TimeDependent.cc
```

#### 7. **了解材料模型**
Python:
```bash
notepad d:\EASE\pylith\pylith\materials\Elasticity.py
```
C++:
```bash
notepad d:\EASE\pylith\libsrc\pylith\materials\Elasticity.cc
```

#### 8. **了解邊界條件**
Python:
```bash
notepad d:\EASE\pylith\pylith\bc\DirichletTimeDependent.py
```
C++:
```bash
notepad d:\EASE\pylith\libsrc\pylith\bc\DirichletTimeDependent.cc
```

#### 9. **閱讀文檔**
線上版:
```
https://pylith.readthedocs.io/
```
本地版:
```bash
cd d:\EASE\pylith\docs
python -m http.server 8000
# 訪問 http://localhost:8000
```

#### 10. **運行測試**
```bash
cd d:\EASE\pylith\tests\pytests
pytest
```

---

## 🌐 線上資源

- **官方網站**: https://geodynamics.org/resources/pylith
- **文檔**: https://pylith.readthedocs.io/
- **GitHub**: https://github.com/geodynamics/pylith
- **社區論壇**: https://community.geodynamics.org
- **教學**: https://geodynamics.org/courses/PyLith

---

## 📞 獲取幫助

如果遇到問題，請按以下順序尋求幫助：

1. **查閱文檔**: `d:\EASE\pylith\docs\` 或 https://pylith.readthedocs.io/
2. **查看範例**: `d:\EASE\pylith\examples\`
3. **搜索論壇**: https://community.geodynamics.org
4. **提交問題**: https://github.com/geodynamics/pylith/issues

---

**最後更新**: 2025年12月8日
**創建者**: GitHub Copilot
**適用版本**: PyLith 3.0+
