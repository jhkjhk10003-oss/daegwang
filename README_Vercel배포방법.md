# 제주대광교회 Vercel 배포 안내

Google Apps Script 웹 앱을 깔끔한 주소(`https://프로젝트명.vercel.app`)와 관리자 주소(`https://프로젝트명.vercel.app/admin`)로 연결하기 위한 Vercel 배포 패키지입니다.

## 포함된 파일
- `index.html` : 제주대광교회 홈페이지 래퍼 (`/` 접속 시 표시)
- `admin.html` : 제주대광교회 주보 관리 래퍼 (`/admin` 접속 시 표시, 검색 엔진 비공개 `noindex, nofollow` 설정)
- `vercel.json` : `cleanUrls: true` 설정으로 `.html` 확장자 없이 `/admin` 주소로 바로 연결
- `README_Vercel배포방법.md` : 본 배포 안내서

---

## 배포 방법 (GitHub → Vercel)

### 1단계: GitHub에 파일 올리기
1. [GitHub](https://github.com)에 로그인한 뒤 새 저장소(**New repository**)를 만듭니다. (예: `jejudk`)
2. 압축을 푼 4개 파일(`index.html`, `admin.html`, `vercel.json`, `README_Vercel배포방법.md`)을 저장소 최상위 폴더에 업로드(**Add file → Upload files**)하고 **Commit changes**를 클릭합니다.

### 2단계: Vercel에 연결하여 배포하기
1. [Vercel](https://vercel.com)에 로그인합니다. (GitHub 계정으로 로그인하면 가장 간편합니다.)
2. 대시보드에서 **Add New... → Project**를 클릭합니다.
3. 방금 만든 GitHub 저장소(`jejudk`) 옆의 **Import** 버튼을 클릭합니다.
4. **Project Name**을 원하는 깔끔한 이름으로 설정합니다. (예: `jejudk`)
   - 별도 빌드 설정(Framework Preset, Build Command 등)은 **기본값 그대로** 두시면 됩니다.
5. **Deploy** 버튼을 클릭합니다. 수 초 내에 배포가 완료됩니다.

### 3단계: 접속 주소 확인
- **공개 홈페이지**: `https://jejudk.vercel.app`
- **주보 관리 페이지**: `https://jejudk.vercel.app/admin`

> 이후 파일 내용을 수정해 GitHub에 다시 올리면 Vercel이 자동으로 재배포합니다.

---

## Google Apps Script(`Code.gs`) 주의사항

### 1. iframe 허용 설정 유지
현재 패키지는 Google Apps Script 웹 앱을 `<iframe>`으로 불러옵니다. `Code.gs`의 `doGet(e)` 반환 부분에 아래 옵션이 반드시 유지되어야 합니다.

```javascript
return HtmlService.createHtmlOutputFromFile('...') // 또는 createTemplateFromFile(...).evaluate()
  .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
```

이 설정이 빠져 있으면 Vercel 주소에서 화면이 빈 페이지로 보이거나 차단될 수 있습니다.

### 2. 인쇄 및 팝업 동작 안내
- 브라우저 정책상 `<iframe>` 내부에서 `window.print()` 또는 새 창 팝업(`target="_blank"`)이 일부 기기/브라우저(특히 모바일 Safari 등)에서 제한될 수 있습니다.
- 인쇄가 원활하지 않을 경우:
  - 주보/관리 화면의 링크에 `target="_blank" rel="noopener noreferrer"`를 사용해 새 탭에서 열도록 하거나,
  - `window.open('Apps Script URL', '_blank')`로 원본 페이지를 새 창에서 연 뒤 인쇄하는 방식을 권장합니다.
- 초기 로딩이 지연될 때는 10초 후 화면 하단에 나타나는 **직접 열기** 링크로 원본 Apps Script 페이지에 바로 접속할 수 있습니다.
