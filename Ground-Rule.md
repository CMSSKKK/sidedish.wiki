## Ground Rule
- 데일리스크럼: 오전 10시 10분
- 회의 시간: 데일리스크럼 후 오전 11시까지 자유롭게 진행(회의안건 없으면 언제든지 종료가능)
- 회고 및 공유: 오후 5시 30분 (회의도 진행가능)

## Branch 구조
```
└── team-04
   └── deploy
   └── dev
        ├── dev-BE
        │    ├── feature/be/-
        │    └── feature/be/-
        └── dev-FE
             ├── feature/fe/-
             └── feature/fe/-
```

- `team-04`: 최종 PR 머지되면 upstream에서 pull
- `deploy`: 목표한 기능이 완성되면, merge해서 배포
- `dev`: 1,2,3차 PR FE/BE 모두 merge되면 upstream을 통한 rebase
- `dev-BE`, `dev-FE`: 각 파트별 upstream으로 PR 보내는 브랜치
- `feature`: 기능 개발 후 `dev-BE`, `dev-FE`브랜치로 pr 혹은 merge (팀원끼리 리뷰)

## git commit convention

|타입|설명|
|---|---|
|`Feat`|새로운 기능 추가|
|`Fix`|버그 수정|
|`Docs`|문서 작업, 수정|
|`Refactor`|코드 리팩토링|
|`Style`|코드 컨벤션 수정(함수/ 변수명 변경 포함)|
|`Test`|테스트 코드 작성|
|`Chore`|소스 코드를 건들지 않는 작업(빌드 업무 수정)|