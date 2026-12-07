# KTPT 작업 및 재현 아카이브

2026-12-07 로컬 보존 ZIP에서 복구한 공개용 기록입니다. 삭제 작업은 수행하지 않았습니다.

## 포함 범위
KTPT 프론트엔드·서버 코드, 상품 데이터, 공개 이미지, 관리자 이미지 편집, Supabase 마이그레이션, 노션 전달 도구, 프롬프트·검수 기록, 2권 첫 워크시트 제작 스크립트를 다운로드 패키지에 보존했습니다. manifest.json은 포함/제외 파일을 모두 기록합니다.

## 작업 흐름
1. KTPT: 영어 메뉴·USD 가격, 한국 K-12 커리큘럼을 해외 학생·학부모·교사에게 소개하는 마켓플레이스 구축.
2. 상품: 원본 페이지와 연결된 워크시트 미리보기, $1 표시, 관리자 숨김·삭제 및 프롬프트/참조 이미지 복사·붙여넣기 편집.
3. 전달: 2페이지 flattened PDF를 Notion file 블록에 연결. 구매 시스템 도입 전 공개 다운로드. 구매 권한 확인 구조는 별도 유지.
4. 이미지: 실제 워크시트 참조로 학습 장면 생성, 손목·연필 오류 재검수. 2026-11-02 대화 시점 221개 상품 이미지 로딩·노션 연결 기록이 존재함. 이는 현재 사이트의 재실측을 의미하지 않음.
5. 2권: 원본 p.4 Drink Up!을 어휘/읽기/문장/글쓰기 4페이지로 제작. 이후 본문 13pt·지문 14pt, 필기 가이드 30pt 높이로 확대. create-book2-pilot.py 참조.

## 웹사이트 재현
Node.js 24 이상과 Python을 준비합니다. ZIP을 풀고 ktpt/korea-teacher-resources에서 package.json 및 package-lock.json을 확인한 뒤 npm ci, npm run typecheck, npm run dev 순서로 실행합니다. 실제 배포는 npm run build:vinext 후 생성된 Wrangler 설정을 사용합니다. historical scripts는 절대 경로·환경·DB 프로젝트를 검토한 후 실행하세요. 배포/삭제/업로드 스크립트를 무조건 일괄 실행하지 마세요.

Supabase 새 프로젝트를 만든 후 supabase 폴더의 SQL을 순서대로 검토·적용합니다. .env.example이 있으면 참고하고 NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY를 로컬에 설정합니다. 비밀키를 Git에 넣지 마세요. Auth Site URL·Redirect URLs·메일 서비스·Google OAuth·Cloudflare 계정은 각자 구성해야 합니다. 기존 계정 데이터, 비밀번호, 구매 권한 및 Storage 비공개 객체는 이 공개본만으로 복원되지 않습니다.

## 워크시트 재현
create-book2-pilot.py의 ROOT와 OUT을 현재 경로로 변경하고 reportlab, pymupdf를 설치합니다. 개인이 정당하게 보유한 Comic Sans 폰트 comic.ttf/comicbd.ttf와 스크립트가 요구하는 voxel milk/banana 이미지 파일을 준비하세요. 2권 원본 p.4는 학습 주제의 근거입니다. 실행하면 일반 PDF, 300dpi flattened PDF, 4개 PNG, 정답 JSON, 학습 정보 및 HTML 미리보기가 생성됩니다. 교재 원본·상용 폰트의 전체 재배포는 이 아카이브에서 보장하지 않습니다. 생성 모델의 동일한 픽셀 결과는 보장되지 않습니다.

## 노션 전달 재현
공식 Notion CLI에 본인 계정으로 로그인하고 새 상위 페이지를 구성합니다. upload-notion-workbooks.mjs 및 register-notion-delivery.mjs를 참조하세요. 파일은 pdf 블록 대신 file 블록에 넣고, 페이지를 공개한 뒤 실제 public_url을 확인해 연결합니다. 기존 공개 주소는 외부 서비스 링크이며 영구 보존을 보장하지 않습니다. 노션의 사람 확인으로 익명 다운로드 전수 검증은 완료하지 못했으며, p.251 다운로드 파일은 당시 SHA-256 원본 일치 확인 기록이 있습니다.

## 제외·한계
비밀키, .env, 인증 세션, Git 이력, 캐시·빌드 산출물·temp, 무검수 대화 원문과 개인정보를 제외/마스킹했습니다. 개인정보·비밀값 마스킹으로 일부 스크립트는 환경값 보충이 필요합니다. 파일별 제외 사유는 manifest.json에 있습니다. 로컬의 약 3.5GB 비공개 보존 ZIP은 그대로 남아 있습니다. 데이터베이스와 외부 계정까지 모두 복원하는 완전한 백업으로 이 공개본을 표현하지 않습니다.

기존 공개 워크북 라이브러리: https://kingspledu.github.io/100-words-worksheet-library/
