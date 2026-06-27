# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 프로젝트 개요

화학자재 거래처 업체별 상담·샘플 이력과 화학 지식을 관리하는 **단일 HTML 파일 웹앱**.
서버·빌드 도구 없이 `index.html`을 브라우저에서 더블클릭하면 바로 실행된다.

---

## 실행 방법

```
index.html 파일을 브라우저에서 열면 끝 (빌드·서버 불필요)
```

개발 중 변경사항 확인: 파일 저장 후 브라우저 새로고침(F5).

---

## 기술 스택

- **단일 파일**: `index.html` 하나에 HTML + CSS + JS 모두 포함
- **외부 의존성 없음**: CDN·npm·번들러 사용 금지
- **저장소**: `localStorage` 키 `chem_crm_data` 하나에 전체 데이터를 JSON으로 직렬화

---

## 데이터 구조 (localStorage)

```js
// localStorage.getItem('chem_crm_data') → JSON.parse 결과
{
  companies: [
    {
      id: string,          // crypto.randomUUID()
      name: string,        // 업체명
      contact: string,     // 담당자 이름
      phone: string,       // 연락처
      items: string,       // 취급 품목
      notes: string,       // 특이사항
      consultations: [
        {
          id: string,
          date: string,    // "YYYY-MM-DD"
          method: string,  // "전화" | "방문" | "이메일" | "기타"
          content: string,
          action: string   // 다음 액션 (선택)
        }
      ],
      samples: [
        {
          id: string,
          date: string,
          sampleName: string,
          quantity: string,
          result: string   // 검토 결과 및 의견
        }
      ]
    }
  ],
  knowledgeNotes: [
    {
      id: string,
      title: string,
      body: string,
      tags: string[],      // 키워드 배열
      companyId: string,   // 연관 업체 id (없으면 "")
      date: string         // "YYYY-MM-DD"
    }
  ]
}
```

데이터 변경 후에는 **항상** `saveData()` 를 호출해 localStorage에 즉시 반영한다.

---

## 화면(뷰) 구성

앱은 SPA 방식으로 뷰를 전환한다. `showView(viewName)` 함수가 해당 섹션만 표시하고 나머지를 숨긴다.

| 뷰 ID | 설명 |
|-------|------|
| `view-companies` | 업체 목록 (기본 화면) |
| `view-company-detail` | 업체 상세 — 상담/견본/관련 노트 탭 포함 |
| `view-samples` | 견본 전체 보기 (전 업체 통합) |
| `view-knowledge` | 화학 지식 노트 목록 |
| `view-settings` | JSON 내보내기/가져오기 |

---

## UX 핵심 원칙

### 1. 편리한 입력·편집
- 모든 추가/수정 폼은 **인라인 모달**로 열린다 (페이지 이동 없음)
- 날짜 필드 기본값은 오늘(`new Date().toISOString().slice(0,10)`)
- 폼 제출 후 입력 필드를 초기화하고 모달을 닫은 뒤 목록을 즉시 재렌더링

### 2. 쌓이는 목록
- 각 목록은 **날짜 내림차순**(최신이 위)으로 정렬
- 항목 추가 시 목록 상단에 새 카드가 나타나야 함
- 빈 목록에는 안내 문구("아직 기록이 없습니다") 표시

### 3. 영구 저장 (localStorage)
- 모든 CRUD 작업 직후 `saveData()` 호출 — 별도 저장 버튼 없음
- 앱 초기화 시 `loadData()`로 localStorage를 읽어 상태 복원
- localStorage가 비어 있으면 빈 초기 구조(`{ companies: [], knowledgeNotes: [] }`)로 시작

### 4. 검색/필터
- 업체 목록: 업체명 실시간 필터 (input 이벤트마다 재렌더링)
- 견본 전체 보기: 업체명·견본명 텍스트 검색 + 날짜 범위 필터
- 지식 노트: 제목·태그·관련 업체명 통합 검색

---

## 코딩 컨벤션

- ID 생성: `crypto.randomUUID()`
- 날짜 형식: `"YYYY-MM-DD"` 문자열 (Date 객체 저장 금지)
- 렌더링: DOM을 직접 조작하지 않고 해당 뷰 전체를 `innerHTML`로 교체하는 방식 사용
- 이벤트: 동적 목록은 **이벤트 위임**(부모에 리스너) 방식으로 처리
- 스타일: `<style>` 태그를 `<head>` 안에 모두 집중; 인라인 스타일 사용 금지

---

## 범위 밖 (구현 금지)

- 서버 통신, 외부 API 호출
- 사용자 계정·로그인
- 첨부파일 업로드
- 알림/리마인더
- 엑셀·CSV 내보내기 (JSON만)
