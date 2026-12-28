# PholidoFEA
## Copyright (c) 2026 HE-HSING CHEN
## License: CC-BY-SA-4.0
## Additional permission and exclusions: Legal/DocumentationLicense.md
## Author: HE-HSING CHEN
## Date: 2026-12-17

# PholidoFEA Product Overview
## 產品簡介 

- PholidoFEA is an open-source finite element analysis application for structural and solid mechanics in Rhino. Its command-based workflow connects CAD geometry, model assembly, numerical solution and result interpretation without requiring a Grasshopper definition.
- PholidoFEA 是在 Rhino 中進行結構與固體力學分析的開源有限元素程式。透過原生指令串聯 CAD 幾何、模型組合、數值求解與結果判讀，使用者不必另建 Grasshopper 定義檔。

- The name comes from Pholidota, the order of pangolins. The project is designed for engineering studies, teaching, numerical verification and collaborative development.
- 名稱源自穿山甲所屬的鱗甲目（Pholidota）。本專案面向工程研究、教學、數值驗證與開源協作開發。

- The supported operating platform is Windows 10/11 x64. Development uses Rhino 7 and its IronPython 2.7 front end, with numerical work in an application-local CPython process. Rhino 8/9 are target hosts whose native compatibility still requires validation.
- 適用作業平台為 Windows 10／11 x64。目前以 Rhino 7 與內建 IronPython 2.7 開發操作介面，數值工作由程式資料夾內的獨立 CPython 程序執行。Rhino 8／9 為目標主機，原生相容性仍待驗證。

# Current capabilities
## 目前支援與特色

- Models linked to CAD. Named meshes retain their source geometry and separate records for materials, sections, boundaries and assemblies. Source changes can be identified before rebuilding or solving.
- 與 CAD 關聯的模型。具名網格保留來源幾何，材料、截面、邊界與組合關係分別記錄，可在重建網格或求解前辨識來源變更。

- Elements and sections. Combine trusses, Euler–Bernoulli and Timoshenko beams, open-section beams with warping, connectors, plane-stress elements, membranes, shells, lattices, Tet and Hex (Hexahedral) solids. Beam sections can use coefficients, profile dimensions, Rhino outlines or supported variation along connected members.
- 元素與截面。可選桁架、Euler–Bernoulli 梁、Timoshenko 梁、具有翹曲的開口斷面梁、連接器、平面應力元素、膜、殼、晶格、四面體 Tet 與六面體 Hex (Hexahedral) 實體。梁截面可由係數、型鋼尺寸、Rhino 輪廓或支援的連續桿鏈變截面定義。

- Mesh generation. Use constrained surface/volume meshing, regular surface-patch maps, shared-node partitions and supported structured or swept Hex blocks. Optional Tet working-copy candidates are compared using declared mesh-quality and geometry criteria.
- 網格生成。提供受限曲面／體積建網、規則曲面分塊映射、共節點分區，以及支援的結構化或掃掠 Hex 分塊。Tet 可在工作副本上比較候選幾何，依明定的網格品質與幾何準則選擇。

- Loads and assembly. Assign supports, prescribed motion and point/line/surface loads to Rhino geometry. Reference couplings and Tie, Contact or Friction relationships connect supported combinations of separate meshes and element dimensions.
- 荷載與模型組合。可在 Rhino 幾何上設定支承、規定運動及點／線／面荷載。參考耦合與 Tie、Contact、Friction 關係可連接符合條件的獨立網格與不同維度元素。

- Analysis procedures. Run linear statics, small-strain elastoplastic analysis, eligible elastic NLGEOM statics, natural modes and implicit transient response. Preliminary modes can guide Rayleigh damping, and transient storage frequency is independent of the solver increment.
- 分析程序。可執行線性靜力、小應變彈塑性、符合條件的彈性 NLGEOM 靜力、自然模態及隱式暫態分析。前置模態可協助設定 Rayleigh 阻尼，暫態結果的儲存頻率與求解增量分開控制。

- Results in two viewers. Gmsh and Rhino Bake share field definitions and plot controls. Inspect local member forces, stress/strain invariants, displacements, modal shapes, extrema and supported vector/field-line displays. Gmsh adds saved-step playback, animation, node selection and section cuts.
- 雙檢視器結果判讀。Gmsh 與 Rhino Bake 共用場量定義及繪圖設定，可檢查局部桿端內力、應力／應變不變量、位移、模態、極值及支援的向量／流場圖。Gmsh 另提供已儲存分析步翻閱、動畫、節點選取與剖切。

- Reproducible projects. Keep model and result JSON files with the analysis project, reopen saved results without solving again, and use the private local runtime and adjustable CPU/thread/RAM settings across installations.
- 可重現的分析專案。模型與結果 JSON 隨分析專案保存，已存結果可直接重開。各安裝使用獨立的本地執行環境，並可調整 CPU、執行緒與 RAM 配置。

- Documented verification. VerifyFEA connects named test programs with the Manual and Verification books. Reference quantities, assumptions and tolerances are recorded so users and contributors can inspect the numerical methods.
- 有文件依據的驗證。VerifyFEA 將具名測試程式與 Manual、Verification 串聯，記錄參考量、假設與容許誤差，供使用者及協作者檢視數值方法。

Coverage depends on the element, material, section, analysis procedure and interface. The Manual defines the current limits and RunFEA checks supported combinations. Independently verify the model, convergence and results before engineering use.
支援範圍取決於元素、材料、截面、分析程序與介面組合。現行限制由 Manual 定義，RunFEA 會檢查支援組合。工程應用前仍須獨立核對模型、收斂性與結果。
