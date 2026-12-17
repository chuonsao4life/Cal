# Đóng gói & Cài đặt Ứng dụng Qt6 C++ cho Windows (`.exe`) và Linux (`.deb`) qua GitHub Actions

Tài liệu này mô tả quy trình tự động biên dịch, kiểm thử và đóng gói ứng dụng máy tính Qt6 C++ thành file cài đặt cho cả hai nền tảng **Windows (`Calculator-Setup.exe`)** và **Linux Ubuntu/Debian (`calculator_<version>_amd64.deb`)** bằng **GitHub Actions**, giúp người dùng cài đặt và chạy trực tiếp mà không cần tự biên dịch mã nguồn hay cài đặt môi trường phát triển.

- [Phần I: Đóng gói & Cài đặt trên Windows (`.exe`)](#phần-i-đóng-gói--cài-đặt-trên-windows-exe)
  - [1.1. Hướng dẫn nhanh cho người dùng Windows](#11-hướng-dẫn-nhanh-cho-người-dùng-windows)
  - [1.2. Các bước đã thực hiện](#12-các-bước-đã-thực-hiện)
  - [1.3. Giải thích chi tiết file `.github/workflows/build-windows.yml`](#13-giải-thích-chi-tiết-file-githubworkflowsbuild-windowsyml)
- [Phần II: Đóng gói & Cài đặt trên Linux (`.deb`)](#phần-ii-đóng-gói--cài-đặt-trên-linux-deb)
  - [2.1. Các bước đã thực hiện](#21-các-bước-đã-thực-hiện)
  - [2.2. Giải thích chi tiết file `.github/workflows/build-linux.yml`](#22-giải-thích-chi-tiết-file-githubworkflowsbuild-linuxyml)
  - [2.3. Hướng dẫn nhanh cho người dùng Linux (Ubuntu / Debian)](#23-hướng-dẫn-nhanh-cho-người-dùng-linux-ubuntu--debian)

---

## Phần I: Đóng gói & Cài đặt trên Windows (`.exe`)

Đóng gói ứng dụng thành **duy nhất 1 file cài đặt Windows (`Calculator-Setup.exe`)** bằng **GitHub Actions + Inno Setup**, chạy trực tiếp trên máy Windows sạch **mà không cần cài đặt bất kỳ môi trường phát triển hay thư viện phụ thuộc nào**.

### 1.1. Hướng dẫn nhanh cho người dùng Windows

1. Tải **`Calculator-Setup.exe`** từ tab **Actions** (mục *Artifacts → `Calculator-Setup-Windows`*) hoặc từ mục **Releases** của repository.
2. Click đúp vào **`Calculator-Setup.exe`** để cài đặt.
   > **Lưu ý:** Vì file cài đặt chưa gắn chứng chỉ ký số thương mại, lần đầu chạy Windows Defender SmartScreen có thể hiển thị *"Windows protected your PC"* → chọn **More info → Run anyway** để tiếp tục.
3. Bấm **Next → Install → Finish** và mở ứng dụng **Calculator** trực tiếp từ Start Menu hoặc Desktop.

### 1.2. Các bước đã thực hiện

#### Bước 1: Tạo script (`installer/setup.iss`) để Inno Setup đóng gói 1 file `.exe` duy nhất
- Nén toàn bộ thư mục phát hành (`dist/` chứa file thực thi và các thư viện phụ thuộc) để giảm dung lượng.
- Thiết lập `PrivilegesRequired=lowest` để cài đặt vào thư mục người dùng mà **không yêu cầu quyền Administrator**.
- Tự động tạo shortcut trong **Start Menu**, tùy chọn biểu tượng ngoài **Desktop**, tùy chọn mở ứng dụng ngay sau khi cài và đăng ký trình gỡ cài đặt chuẩn trong *Windows Settings → Apps*.

#### Bước 2: Tạo script để thiết lập quy trình build tự động trên GitHub Actions (`.github/workflows/build-windows.yml`)
Tạo workflow chạy trên máy ảo cloud **`windows-latest`** của GitHub để tự động biên dịch bản Release, chạy test offscreen, gom toàn bộ DLL phụ thuộc (Qt6 + MSVC Runtime), đóng gói bằng Inno Setup theo kịch bản (Bước 1) và xuất bản file **`Calculator-Setup.exe`** (xem giải thích chi tiết từng thành phần ở [Mục 1.3](#13-giải-thích-chi-tiết-file-githubworkflowsbuild-windowsyml)).

#### Bước 3: Đẩy cấu hình lên GitHub và chạy tự động workflow
- Đẩy lên GitHub kèm `.gitignore`.
- GitHub Actions tự động thực thi toàn bộ quy trình build, test, đóng gói và tạo thành công file **`Calculator-Setup.exe`**.

#### Bước 4: Tải và kiểm chứng thực tế trên máy Windows sạch
- Tải `Calculator-Setup.exe` từ **GitHub Actions (Artifacts)** hoặc **Releases**.
- Cài đặt và chạy trực tiếp trên môi trường Windows không cài sẵn Qt, không cài trình biên dịch C++ và không cài thêm runtime nào khác.

### 1.3. Giải thích chi tiết file `.github/workflows/build-windows.yml`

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

## Phần II: Đóng gói & Cài đặt trên Linux (`.deb`)

Đóng gói ứng dụng thành **duy nhất 1 file cài đặt Debian/Ubuntu (`calculator_<version>_amd64.deb`)** bằng **GitHub Actions + `dpkg-deb`**, giúp người dùng cài đặt trực tiếp trên máy Linux **mà không cần tự biên dịch mã nguồn hay cài đặt môi trường phát triển** (các thư viện runtime Qt6 cần thiết sẽ được `apt` tự động tải kèm theo khai báo `Depends`).

### 2.1. Các bước đã thực hiện

#### Bước 1: Thiết lập quy trình build & đóng gói gói `.deb` trên GitHub Actions (`.github/workflows/build-linux.yml`)
Tạo workflow chạy trên máy ảo cloud **`ubuntu-24.04`** của GitHub để tự động cài công cụ biên dịch, build bản Release, chạy test offscreen, tự động dò thư viện phụ thuộc bằng `dpkg-shlibdeps`, đóng gói cấu trúc chuẩn Debian (`DEBIAN/control`, `/usr/bin/calculator`, `/usr/share/applications/calculator.desktop`) bằng `dpkg-deb` và xuất bản file **`calculator_<version>_amd64.deb`** (xem giải thích chi tiết từng thành phần ở [Mục 2.2](#22-giải-thích-chi-tiết-file-githubworkflowsbuild-linuxyml)).

#### Bước 2: Đẩy cấu hình lên GitHub và chạy workflow
- Sử dụng `.gitignore` để giữ kho lưu trữ sạch sẽ, sau đó đẩy lên GitHub (`git push`).
- GitHub Actions tự động thực thi toàn bộ quy trình build, test, đóng gói và tạo thành công file **`.deb`**.

#### Bước 3: Tải và kiểm chứng thực tế trên máy Linux (Ubuntu / Debian)
- Tải file `.deb` từ **GitHub Actions (Artifacts)** hoặc **Releases**.
- Cài đặt trực tiếp bằng `sudo apt install ./calculator_*.deb` để hệ thống tự nạp các thư viện runtime Qt6 cần thiết và mở ứng dụng từ Applications Menu hoặc terminal.

### 2.2. Giải thích chi tiết file `.github/workflows/build-linux.yml`

```yaml
name: Build Linux Package (.deb)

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
  build-linux-deb:
    runs-on: ubuntu-24.04
```

Workflow này tự động kích hoạt khi đẩy code hoặc tạo Pull Request vào nhánh chính (`main`/`master`), khi đẩy tag phiên bản (`v*`), hoặc khi bấm chạy thủ công trên GitHub (`workflow_dispatch`). Toàn bộ quy trình chạy trên máy ảo `ubuntu-24.04` với quyền `contents: write` để tự động tạo GitHub Release và đính kèm file `.deb` ở bước cuối.

1. **Tải mã nguồn**
   ```yaml
   - name: Checkout repository
     uses: actions/checkout@v4
   ```
   - Tải mã nguồn hiện tại của repository về máy ảo runner để chuẩn bị biên dịch.

2. **Cài đặt các gói phụ thuộc để biên dịch và đóng gói**
   ```yaml
   - name: Install build dependencies (Qt6, CMake, Ninja, dpkg-dev)
     run: |
       sudo apt-get update
       sudo apt-get install -y --no-install-recommends \
         build-essential \
         cmake \
         ninja-build \
         qt6-base-dev \
         dpkg-dev
   ```
   - Cập nhật danh sách gói và cài bộ công cụ cần thiết với cờ `--no-install-recommends` để bỏ qua các gói gợi ý không cần thiết, giúp cài nhanh và gọn hơn:
     - `build-essential`: Bộ trình biên dịch C/C++ (`g++`, `make`, `strip`, ...).
     - `cmake` & `ninja-build`: Công cụ cấu hình và biên dịch dự án.
     - `qt6-base-dev`: Thư viện phát triển và header của Qt6 (Core, Gui, Widgets).
     - `dpkg-dev`: Chứa các công cụ đóng gói Debian như `dpkg-shlibdeps` và `dpkg-deb`.

3. **Cấu hình và biên dịch bản Release**
   ```yaml
   - name: Configure and Build (Release)
     run: |
       cmake -S . -B build -G Ninja \
         -DCMAKE_BUILD_TYPE=Release \
         -DBUILD_TESTING=ON
       cmake --build build --parallel
   ```
   - **Lệnh 1 (`cmake -S . -B build ...`) — Cấu hình (Configure):** Đọc `CMakeLists.txt` ở thư mục gốc và sinh kịch bản build vào `build/` (chưa biên dịch ra file thực thi):
     - `-G Ninja`: Dùng **Ninja** làm hệ thống build để biên dịch nhanh hơn.
     - `-DCMAKE_BUILD_TYPE=Release`: Chọn chế độ Release tối ưu hiệu năng và dung lượng.
     - `-DBUILD_TESTING=ON`: Bật biên dịch kèm bộ kiểm thử tự động.
   - **Lệnh 2 (`cmake --build build --parallel`) — Biên dịch (Build):** Chạy biên dịch song song trên nhiều lõi CPU để tạo ra `build/calculator` và các file test.

4. **Chạy kiểm thử tự động ở chế độ không màn hình**
   ```yaml
   - name: Run Automated Tests (Offscreen)
     env:
       QT_QPA_PLATFORM: offscreen
     run: |
       ctest --test-dir build --output-on-failure
   ```
   - Thiết lập biến môi trường `QT_QPA_PLATFORM: offscreen` để ứng dụng Qt chạy ở chế độ không cần màn hình đồ họa thật (headless), tránh lỗi GUI trên máy ảo CI.
   - Chạy `ctest --test-dir build --output-on-failure`: Thực thi toàn bộ bộ test và chỉ in log chi tiết khi có test lỗi; nếu có test thất bại, workflow sẽ dừng ngay để không phát hành bản lỗi.

5. **Đóng gói file cài đặt Debian `.deb`**
   Bước này chạy một script bash trong `Build Debian package (.deb)`, gồm 6 đoạn xử lý chính:

   - **Khởi tạo phiên bản, kiến trúc và cấu trúc thư mục chuẩn Debian:**
     ```bash
     set -euo pipefail

     APP_VERSION="1.0.0"
     if [[ "${GITHUB_REF_TYPE:-}" == "tag" && "${GITHUB_REF_NAME:-}" =~ ^v?([0-9]+\.[0-9]+\.[0-9]+) ]]; then
       APP_VERSION="${BASH_REMATCH[1]}"
     fi

     ARCH="$(dpkg --print-architecture)"
     PKG_NAME="calculator"
     PKG_DIR="pkg/${PKG_NAME}_${APP_VERSION}_${ARCH}"
     OUT_DIR="Output"
     DEB_FILE="${OUT_DIR}/${PKG_NAME}_${APP_VERSION}_${ARCH}.deb"

     rm -rf pkg "${OUT_DIR}"
     mkdir -p \
       "${PKG_DIR}/DEBIAN" \
       "${PKG_DIR}/usr/bin" \
       "${PKG_DIR}/usr/share/applications" \
       "${OUT_DIR}"
     ```
     - `set -euo pipefail`: Dừng script ngay nếu có lệnh lỗi hoặc biến chưa được khai báo.
     - Tự động xác định `APP_VERSION` (mặc định `1.0.0`; nếu chạy từ tag dạng `vX.Y.Z` sẽ tự trích ra `X.Y.Z`) và kiến trúc máy `ARCH` (ví dụ `amd64`).
     - Tạo cây thư mục chuẩn của một gói Debian: `DEBIAN/` (chứa metadata), `usr/bin/` (chứa file chạy) và `usr/share/applications/` (chứa shortcut menu).

   - **Đưa file thực thi vào gói và tối ưu dung lượng:**
     ```bash
     # Install binary and strip debug symbols
     install -m 0755 build/calculator "${PKG_DIR}/usr/bin/calculator"
     strip --strip-unneeded "${PKG_DIR}/usr/bin/calculator"
     ```
     - `install -m 0755` copy `build/calculator` vào `usr/bin/calculator` kèm quyền thực thi.
     - `strip --strip-unneeded` gỡ bỏ các debug symbols không cần thiết để giảm dung lượng file binary.

   - **Tạo lối tắt hiển thị trong Applications Menu:**
     ```bash
     # Create desktop menu entry
     cat << 'EOF' > "${PKG_DIR}/usr/share/applications/calculator.desktop"
     [Desktop Entry]
     Version=1.0
     Type=Application
     Name=Calculator
     Comment=Simple Qt6 C++ Desktop Calculator
     Exec=/usr/bin/calculator
     Icon=accessories-calculator
     Terminal=false
     Categories=Utility;Calculator;
     EOF
     chmod 0644 "${PKG_DIR}/usr/share/applications/calculator.desktop"
     ```
     - Tạo file `calculator.desktop` khai báo tên, biểu tượng (`accessories-calculator`), đường dẫn thực thi `/usr/bin/calculator` và nhóm `Utility;Calculator;` để sau khi cài, người dùng có thể mở ứng dụng trực tiếp từ menu giao diện Linux.

   - **Tự động dò thư viện phụ thuộc runtime:**
     ```bash
     # Resolve runtime shared library dependencies automatically
     TMP_DEBIAN_DIR="$(mktemp -d)"
     mkdir -p "${TMP_DEBIAN_DIR}/debian"
     cat << 'EOF' > "${TMP_DEBIAN_DIR}/debian/control"
     Source: calculator
     Section: utils
     Priority: optional
     Maintainer: Calculator Maintainers <noreply@github.com>

     Package: calculator
     Architecture: any
     EOF

     SHLIB_DEPS="$(
       cd "${TMP_DEBIAN_DIR}" && \
       dpkg-shlibdeps -O "${GITHUB_WORKSPACE}/build/calculator" | sed 's/^shlibs:Depends=//'
     )"
     rm -rf "${TMP_DEBIAN_DIR}"

     DEPENDS="${SHLIB_DEPS}, qt6-qpa-plugins"
     INSTALLED_SIZE="$(du -sk "${PKG_DIR}/usr" | cut -f1)"
     ```
     - Tạo thư mục tạm chứa `debian/control` tối giản để đáp ứng yêu cầu của `dpkg-shlibdeps`, sau đó quét binary `build/calculator` nhằm tự động liệt kê chính xác các gói thư viện `.so` cần thiết khi chạy.
     - Bổ sung `qt6-qpa-plugins` (plugin hiển thị giao diện Qt trên X11/Wayland) và tính dung lượng cài đặt `INSTALLED_SIZE` (theo KB) bằng `du -sk`.

   - **Tạo file metadata `DEBIAN/control`:**
     ```bash
     # Generate DEBIAN/control metadata
     cat << EOF > "${PKG_DIR}/DEBIAN/control"
     Package: ${PKG_NAME}
     Version: ${APP_VERSION}
     Section: utils
     Priority: optional
     Architecture: ${ARCH}
     Installed-Size: ${INSTALLED_SIZE}
     Depends: ${DEPENDS}
     Maintainer: Calculator Maintainers <noreply@github.com>
     Description: Simple Qt6 C++ Desktop Calculator
      A lightweight desktop calculator application built with Qt6 Widgets and C++17.
     EOF
     chmod 0644 "${PKG_DIR}/DEBIAN/control"
     ```
     - Ghi đầy đủ thông tin quản lý gói (tên gói, phiên bản, kiến trúc, dung lượng, danh sách phụ thuộc `Depends` và mô tả) để `apt`/`dpkg` đọc và tự động cài các thư viện còn thiếu.

   - **Nén thành file `.deb` và kiểm tra đầu ra:**
     ```bash
     # Build the .deb package
     dpkg-deb --build --root-owner-group "${PKG_DIR}" "${DEB_FILE}"

     # Verify generated package metadata and contents
     dpkg-deb --info "${DEB_FILE}"
     dpkg-deb --contents "${DEB_FILE}"
     ```
     - `dpkg-deb --build --root-owner-group` nén toàn bộ thư mục gói thành **`Output/calculator_<version>_<arch>.deb`** với chủ sở hữu file bên trong là `root:root` theo chuẩn Debian.
     - `dpkg-deb --info` và `dpkg-deb --contents` in metadata và danh sách toàn bộ file bên trong gói `.deb` ra log để kiểm chứng.

6. **Tải file `.deb` lên GitHub Actions Artifacts**
   ```yaml
   - name: Upload Linux .deb artifact
     uses: actions/upload-artifact@v4
     with:
       name: Calculator-Linux-Deb
       path: Output/*.deb
       if-no-files-found: error
   ```
   - Upload `Output/*.deb` lên mục **Artifacts** với tên `Calculator-Linux-Deb` để tiện tải về kiểm thử sau mỗi lần push hoặc Pull Request (`if-no-files-found: error` đảm bảo báo lỗi nếu thiếu file).

7. **Tự động tạo hoặc cập nhật GitHub Release**
   ```yaml
   - name: Create or Update GitHub Release
     if: github.event_name != 'pull_request'
     uses: softprops/action-gh-release@v2
     with:
       tag_name: ${{ startsWith(github.ref, 'refs/tags/v') && github.ref_name || 'latest' }}
       name: ${{ startsWith(github.ref, 'refs/tags/v') && format('Calculator {0}', github.ref_name) || 'Latest Build' }}
       files: Output/*.deb
       generate_release_notes: true
   ```
   - Chạy mỗi khi `push` lên nhánh chính, đẩy tag `v*`, hoặc bấm chạy thủ công (bỏ qua khi là Pull Request).
   - Nếu đẩy tag `v*`, tự động tạo **GitHub Release** theo đúng số phiên bản (`Calculator vX.Y.Z`); nếu đẩy code lên `main`/`master`, tự động tạo hoặc cập nhật bản **`Latest Build`** (`tag: latest`) và đính kèm file `Output/*.deb` mới nhất.

### 2.3. Hướng dẫn nhanh cho người dùng Linux (Ubuntu / Debian)

1. Tải file **`calculator_<version>_amd64.deb`** từ tab **Actions** (mục *Artifacts → `Calculator-Linux-Deb`*) hoặc từ mục **Releases** của repository.
2. Mở terminal tại thư mục chứa file vừa tải và cài đặt bằng `apt` (khuyến nghị dùng `apt` thay vì `dpkg -i` để tự động cài đặt các thư viện runtime Qt6 cần thiết):
   ```bash
   sudo apt update
   sudo apt install ./calculator_1.0.0_amd64.deb
   ```
   > **Lưu ý:** Gói `.deb` được biên dịch trên **Ubuntu 24.04** (`ubuntu-24.04`), tương thích tốt nhất với Ubuntu 24.04 hoặc các bản phân phối Linux dùng cùng bộ thư viện hệ thống/Qt6.
3. Mở ứng dụng **Calculator** trực tiếp từ **Applications Menu** hoặc chạy lệnh `calculator` trong terminal (khi cần gỡ cài đặt, chạy `sudo apt remove calculator`).
