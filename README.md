# Đóng gói & Chạy Ứng dụng Qt6 C++ trên Windows Không Cần Cài Đặt Môi Trường (qua GitHub Actions)

Tài liệu này mô tả các bước đã thực hiện để tự động biên dịch và đóng gói ứng dụng máy tính Qt6 C++ thành **duy nhất 1 file cài đặt Windows (`Calculator-Setup.exe`)** bằng **GitHub Actions + Inno Setup**, để chứng minh rằng ứng dụng có thể chạy trực tiếp trên máy Windows sạch **mà không cần cài đặt bất kỳ môi trường phát triển hay thư viện phụ thuộc nào**.

---

## 1. Các bước đã thực hiện

### Bước 1: Tạo script (`installer/setup.iss`) để Inno Setup đóng gói 1 file `.exe` duy nhất
- Nén toàn bộ thư mục phát hành (`dist/` chứa file thực thi và các thư viện phụ thuộc) để giảm dung lượng.
- Thiết lập `PrivilegesRequired=lowest` để cài đặt vào thư mục người dùng mà **không yêu cầu quyền Administrator**.
- Tự động tạo shortcut trong **Start Menu**, tùy chọn biểu tượng ngoài **Desktop**, tùy chọn mở ứng dụng ngay sau khi cài và đăng ký trình gỡ cài đặt chuẩn trong *Windows Settings → Apps*.

### Bước 2: Tạo script để thiết lập quy trình build tự động trên GitHub Actions (`.github/workflows/build-windows.yml`)
Tạo workflow chạy trên máy ảo cloud **`windows-latest`** của GitHub để tự động biên dịch bản Release, chạy test offscreen, gom toàn bộ DLL phụ thuộc (Qt6 + MSVC Runtime), đóng gói bằng Inno Setup theo kịch bản (Bước 1) và xuất bản file **`Calculator-Setup.exe`** (xem giải thích chi tiết từng thành phần ở [Mục 2](#2-giải-thích-chi-tiết-file-githubworkflowsbuild-windowsyml)).

### Bước 3: Đẩy cấu hình lên GitHub và chạy tự động workflow
- Đẩy lên GitHub kèm `.gitignore`.
- GitHub Actions tự động thực thi toàn bộ quy trình build, test, đóng gói và tạo thành công file **`Calculator-Setup.exe`**.

### Bước 4: Tải và kiểm chứng thực tế trên máy Windows sạch
- Tải `Calculator-Setup.exe` từ **GitHub Actions (Artifacts)** hoặc **Releases**.
- Cài đặt và chạy trực tiếp trên môi trường Windows không cài sẵn Qt, không cài trình biên dịch C++ và không cài thêm runtime nào khác.

---

## 2. Giải thích chi tiết file `.github/workflows/build-windows.yml`

```yaml
name: Build Windows Installer (.exe)

on:
  push:
    branches: ["main", "master"]
    tags: ["v*"]
  pull_request:
    branches: ["main", "master"]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build-windows:
    runs-on: windows-latest
```

Workflow này tự động kích hoạt khi đẩy code hoặc tạo Pull Request vào nhánh chính (`main`/`master`), khi đẩy tag phiên bản (`v*`), hoặc khi bấm chạy thủ công trên GitHub (`workflow_dispatch`). Toàn bộ quy trình chạy trên máy ảo `windows-latest` (có sẵn Visual Studio/MSVC, CMake, Ninja và Inno Setup 6) với quyền `contents: write` để tự động tạo GitHub Release ở bước cuối.

1. **Tải mã nguồn**
   ```yaml
   - name: Checkout repository
     uses: actions/checkout@v4
   ```
   - Tải mã nguồn hiện tại của repository về máy ảo runner để chuẩn bị biên dịch.

2. **Kích hoạt môi trường biên dịch MSVC x64**
   ```yaml
   - name: Setup MSVC x64 developer environment
     uses: ilammy/msvc-dev-cmd@v1
     with:
       arch: x64
   ```
   - Khởi tạo môi trường trình biên dịch **Microsoft Visual C++ (MSVC) 64-bit** (tương đương chạy `vcvars64.bat`), tự động nạp các biến môi trường như `PATH`, `INCLUDE`, `LIB` và đặc biệt là `VCToolsRedistDir` (dùng để tìm các file MSVC Runtime DLL ở bước 6).

3. **Cài đặt Qt 6 bản MSVC 2022 64-bit**
   ```yaml
   - name: Install Qt 6 (MSVC 2022 64-bit)
     uses: jurplel/install-qt-action@v4
     with:
       version: "6.8.1"
       host: "windows"
       target: "desktop"
       arch: "win64_msvc2022_64"
       cache: true
   ```
   - Tải và cài đặt bộ thư viện **Qt `6.8.1`** bản `desktop` trên `windows` với kiến trúc `win64_msvc2022_64` (khớp với trình biên dịch MSVC 64-bit ở bước 2).
   - Thiết lập `cache: true` để lưu bộ cài Qt vào cache của GitHub Actions, giúp các lần chạy sau không phải tải lại từ đầu.

4. **Cấu hình và biên dịch bản Release**
   ```yaml
   - name: Configure and Build (Release)
     shell: pwsh
     run: |
       cmake -S . -B build -G Ninja `
         -DCMAKE_BUILD_TYPE=Release `
         -DBUILD_TESTING=ON
       cmake --build build --parallel
   ```
   - **Lệnh 1 (`cmake -S . -B build ...`) — Cấu hình (Configure):** Đọc `CMakeLists.txt` ở thư mục gốc và sinh kịch bản build vào `build/` (chưa biên dịch ra `.exe`):
     - `-G Ninja`: Dùng **Ninja** làm hệ thống build để biên dịch nhanh hơn.
     - `-DCMAKE_BUILD_TYPE=Release`: Chọn chế độ Release tối ưu hiệu năng/dung lượng và dùng DLL Release.
     - `-DBUILD_TESTING=ON`: Bật biên dịch kèm bộ kiểm thử tự động.
   - **Lệnh 2 (`cmake --build build --parallel`) — Biên dịch (Build):** Chạy biên dịch song song trên nhiều lõi CPU để tạo ra `build\calculator.exe` và các file test.

5. **Chạy kiểm thử tự động ở chế độ không màn hình**
   ```yaml
   - name: Run Automated Tests (Offscreen)
     shell: pwsh
     run: |
       $env:QT_QPA_PLATFORM = "offscreen"
       ctest --test-dir build --output-on-failure
   ```
   - Thiết lập `$env:QT_QPA_PLATFORM = "offscreen"` để ứng dụng Qt chạy ở chế độ không cần màn hình đồ họa thật (headless), tránh lỗi GUI trên máy ảo CI.
   - Chạy `ctest --test-dir build --output-on-failure`: Thực thi toàn bộ bộ test và chỉ in log chi tiết khi có test lỗi; nếu có test thất bại, workflow sẽ dừng ngay để không phát hành bản lỗi.

6. **Đóng gói ứng dụng cùng toàn bộ DLL Qt6 và MSVC Runtime**
   ```yaml
   - name: Stage application and bundle Qt + MSVC Runtime DLLs
     shell: pwsh
     run: |
       New-Item -ItemType Directory -Force -Path dist | Out-Null
       Copy-Item build\calculator.exe -Destination dist\calculator.exe

       # Bundle Qt6 DLLs and Windows platform plugins
       windeployqt --release --no-compiler-runtime --no-translations --no-opengl-sw dist\calculator.exe

       # Bundle app-local MSVC C++ Runtime DLLs so target PCs need zero pre-installed environment
       $crtDir = Get-ChildItem -Path "$env:VCToolsRedistDir\x64" -Directory -Filter "Microsoft.VC14*.CRT" | Select-Object -First 1
       if (-not $crtDir) {
         throw "Could not locate MSVC CRT redist directory under $env:VCToolsRedistDir\x64"
       }
       Copy-Item "$($crtDir.FullName)\*.dll" -Destination dist\

       Write-Host "Staged files in dist/:"
       Get-ChildItem -Recurse dist | Select-Object FullName
   ```
   - Tạo thư mục `dist/` và copy `build\calculator.exe` vào đó.
   - Chạy `windeployqt` để tự động copy toàn bộ DLL Qt bản Release (`Qt6Core.dll`, `Qt6Gui.dll`, `Qt6Widgets.dll`, ...) và plugin Windows (`platforms/qwindows.dll`, `styles/`, `imageformats/`):
     - `--no-compiler-runtime`: Không kèm bộ cài `vc_redist` nặng nề vì bước ngay sau sẽ copy trực tiếp các DLL cần thiết.
     - `--no-translations` & `--no-opengl-sw`: Bỏ qua gói dịch và thư viện giả lập OpenGL bằng phần mềm (`opengl32sw.dll`) để giảm dung lượng.
   - **Đóng gói MSVC C++ Runtime (*app-local deployment*):** Tìm thư mục `Microsoft.VC14*.CRT` trong `$env:VCToolsRedistDir\x64` và copy toàn bộ `*.dll` (`vcruntime140.dll`, `msvcp140.dll`, ...) đặt ngay cạnh `calculator.exe`, giúp máy người dùng **không cần cài sẵn Visual C++ Redistributable**.

7. **Đóng gói thành 1 file cài đặt duy nhất bằng Inno Setup**
   ```yaml
   - name: Build single-file installer with Inno Setup
     shell: pwsh
     run: |
       $iscc = (Get-Command iscc -ErrorAction SilentlyContinue)?.Source
       if (-not $iscc) {
         $iscc = "C:\Program Files (x86)\Inno Setup 6\ISCC.exe"
       }
       if (-not (Test-Path $iscc)) {
         throw "Inno Setup compiler (ISCC.exe) not found."
       }

       $appVersion = "1.0.0"
       if ($env:GITHUB_REF_TYPE -eq "tag" -and $env:GITHUB_REF_NAME -match '^v?(\d+\.\d+\.\d+)') {
         $appVersion = $Matches[1]
       }

       & $iscc "/DMyAppVersion=$appVersion" installer\setup.iss

       if (-not (Test-Path Output\Calculator-Setup.exe)) {
         throw "Expected Output\Calculator-Setup.exe was not generated."
       }
       Get-Item Output\Calculator-Setup.exe
   ```
   - Tìm trình biên dịch `ISCC.exe` của Inno Setup trong `PATH` hoặc thư mục cài đặt mặc định.
   - Xác định phiên bản ứng dụng (`$appVersion`): Mặc định là `1.0.0`; nếu chạy từ tag dạng `vX.Y.Z`, tự động trích xuất `X.Y.Z` (ví dụ `v1.2.0` → `1.2.0`).
   - Gọi `ISCC.exe` truyền biến `MyAppVersion` vào `installer\setup.iss` để nén toàn bộ `dist/` thành duy nhất 1 file **`Output\Calculator-Setup.exe`**, sau đó kiểm tra file đầu ra đã tồn tại.

8. **Tải file cài đặt lên GitHub Actions Artifacts**
   ```yaml
   - name: Upload Calculator-Setup.exe artifact
     uses: actions/upload-artifact@v4
     with:
       name: Calculator-Setup-Windows
       path: Output/Calculator-Setup.exe
       if-no-files-found: error
   ```
   - Upload `Output/Calculator-Setup.exe` lên mục **Artifacts** với tên `Calculator-Setup-Windows` để tiện tải về kiểm thử sau mỗi lần push hoặc Pull Request (`if-no-files-found: error` đảm bảo báo lỗi nếu thiếu file).

9. **Tự động tạo hoặc cập nhật GitHub Release**
   ```yaml
   - name: Create or Update GitHub Release
     if: github.event_name != 'pull_request'
     uses: softprops/action-gh-release@v2
     with:
       tag_name: ${{ startsWith(github.ref, 'refs/tags/v') && github.ref_name || 'latest' }}
       name: ${{ startsWith(github.ref, 'refs/tags/v') && format('Calculator {0}', github.ref_name) || 'Latest Build' }}
       files: Output/Calculator-Setup.exe
       generate_release_notes: true
   ```
   - Chạy mỗi khi `push` lên nhánh chính, đẩy tag `v*`, hoặc bấm chạy thủ công (bỏ qua khi là Pull Request).
   - Nếu đẩy tag `v*`, tự động tạo **GitHub Release** theo đúng số phiên bản (`Calculator vX.Y.Z`); nếu đẩy code lên `main`/`master`, tự động tạo hoặc cập nhật bản **`Latest Build`** (`tag: latest`) và đính kèm `Output/Calculator-Setup.exe` mới nhất.

---

## 3. Hướng dẫn nhanh cho người dùng Windows

1. Tải **`Calculator-Setup.exe`** từ tab **Actions** (mục *Artifacts → `Calculator-Setup-Windows`*) hoặc từ mục **Releases** của repository.
2. Click đúp vào **`Calculator-Setup.exe`** để cài đặt.
   > **Lưu ý:** Vì file cài đặt chưa gắn chứng chỉ ký số thương mại, lần đầu chạy Windows Defender SmartScreen có thể hiển thị *"Windows protected your PC"* → chọn **More info → Run anyway** để tiếp tục.
3. Bấm **Next → Install → Finish** và mở ứng dụng **Calculator** trực tiếp từ Start Menu hoặc Desktop.
