# 🧰 frontend-toolkit

> **Claude Code / Codex 전용 프론트엔드 레퍼런스 허브**
> > 이 저장소 URL 하나만 AI에게 제공하면, 아래 12개 레포지토리의 내용을 참고해서 시스템을 구현할 수 있습니다.
> >
> > ---
> >
> > ## 📌 이 저장소의 목적
> >
> > `junginsu-make` 계정에 fork된 11개 + 원본 1개, 총 12개의 프론트엔드 핵심 라이브러리/템플릿을 한 곳에서 관리합니다.
> > Claude Code 또는 Codex에게 이 README URL을 제공하면, 각 레포지토리의 역할과 GitHub URL을 파악하고 필요한 코드를 구현할 수 있습니다.
> >
> > ---
> >
> > ## 🗂️ 레포지토리 목록 (12개)
> >
> > ### 🏗️ 템플릿 / 보일러플레이트 (전체 프로젝트 뼈대)
> >
> > #### 1. SaaS-Boilerplate
> > - **설명**: 서비스 전체 뼈대. 로그인, 회원가입, 결제, 팀 관리까지 웹서비스 하나를 처음부터 끝까지 시작할 수 있는 가장 완성도 높은 패키지. shadcn-ui 공식 포함.
> > - - **GitHub URL**: https://github.com/junginsu-make/SaaS-Boilerplate
> >   - - **언어**: TypeScript
> >     - - **라이선스**: MIT
> >       - - **주요 포함 기능**: 인증(로그인/회원가입), 결제(Stripe), 팀 관리, shadcn-ui, Tailwind CSS
> >        
> >         - #### 2. next-shadcn-dashboard-starter
> >         - - **설명**: 관리자 대시보드 템플릿. 사이드바, 통계 차트, 테이블 등 내부 관리용 페이지 구조가 갖춰진 템플릿.
> >           - - **GitHub URL**: https://github.com/junginsu-make/next-shadcn-dashboard-starter
> >             - - **언어**: TypeScript
> >               - - **라이선스**: MIT
> >                 - - **주요 포함 기능**: Next.js, shadcn-ui, 사이드바 레이아웃, 대시보드 UI
> >                  
> >                   - #### 3. nextjs-starter-medusa
> >                   - - **설명**: 쇼핑몰 템플릿. 상품 목록, 장바구니, 결제 페이지 등 쇼핑몰에 필요한 페이지들이 기본으로 잡혀 있음.
> >                     - - **GitHub URL**: https://github.com/junginsu-make/nextjs-starter-medusa
> >                       - - **언어**: TypeScript
> >                         - - **라이선스**: MIT
> >                           - - **주요 포함 기능**: Next.js, Medusa.js 연동, 상품/장바구니/결제 페이지
> >                            
> >                             - #### 4. shadcn-landing-page
> >                             - - **설명**: 서비스 소개(랜딩) 페이지 전용 템플릿. "우리 서비스는 이런 겁니다~" 하는 첫 화면 소개 페이지.
> >                               - - **GitHub URL**: https://github.com/junginsu-make/shadcn-landing-page
> >                                 - - **언어**: TypeScript
> >                                   - - **라이선스**: MIT
> >                                     - - **주요 포함 기능**: Next.js, shadcn-ui, Tailwind CSS, 반응형 랜딩 페이지 섹션
> >                                      
> >                                       - ---
> >
> > ### ⚙️ 상태 관리 / 데이터 패칭
> >
> > #### 5. zustand
> > - **설명**: 전역 상태 관리 도구. 여러 페이지에서 공통으로 쓰는 데이터(로그인 정보, 장바구니 등)를 관리. 간단하고 가벼워서 요즘 가장 많이 사용.
> > - - **GitHub URL**: https://github.com/junginsu-make/zustand
> >   - - **언어**: TypeScript
> >     - - **라이선스**: MIT
> >       - - **사용 예시**: `const useStore = create((set) => ({ count: 0, inc: () => set((s) => ({ count: s.count + 1 })) }))`
> >        
> >         - #### 6. query (TanStack Query)
> >         - - **설명**: 서버 데이터 불러오기 도구. 서버에서 데이터를 가져올 때 로딩 중, 에러, 성공 상태를 자동으로 관리. "데이터 불러오는 중..." 같은 화면을 쉽게 만들 수 있음.
> >           - - **GitHub URL**: https://github.com/junginsu-make/query
> >             - - **언어**: TypeScript
> >               - - **라이선스**: MIT
> >                 - - **사용 예시**: `const { data, isLoading, error } = useQuery({ queryKey: ['todos'], queryFn: fetchTodos })`
> >                  
> >                   - ---
> >
> > ### 📋 폼 / 입력 관리
> >
> > #### 7. react-hook-form
> > - **설명**: 입력 폼 관리 도구. 로그인, 회원가입, 설문조사처럼 사용자가 뭔가를 입력하는 화면을 만들 때 필요. 입력값 검사(예: 이메일 형식인지 확인)도 해줌.
> > - - **GitHub URL**: https://github.com/junginsu-make/react-hook-form
> >   - - **언어**: TypeScript
> >     - - **라이선스**: MIT
> >       - - **사용 예시**: `const { register, handleSubmit } = useForm(); <input {...register("email", { required: true })} />`
> >        
> >         - ---
> >
> > ### 📊 UI 컴포넌트 (버튼/카드/다이얼로그, 표, 차트, 아이콘, 애니메이션)
> >
> > #### 8. shadcn/ui ⭐ (핵심 UI 라이브러리)
> > - **설명**: 프론트엔드 UI 컴포넌트 라이브러리의 핵심. 버튼, 카드, 다이얼로그, 입력창, 드롭다운 등 아름답고 접근성 높은 컴포넌트를 코드 그대로 복사해서 내 프로젝트에 넣어 쓸 수 있음. 위의 대부분 템플릿들이 이 라이브러리를 기반으로 만들어짐.
> > - - **GitHub URL**: https://github.com/shadcn-ui/ui
> >   - - **공식 문서**: https://ui.shadcn.com/docs
> >     - - **언어**: TypeScript
> >       - - **라이선스**: MIT
> >         - - **주요 포함 컴포넌트**: Button, Card, Dialog, Input, Select, Table, Tabs, Toast, Form 등 50개 이상
> >           - - **특징**: npm 설치가 아닌 소스코드 직접 복사 방식 → 내 프로젝트에 맞게 자유롭게 수정 가능
> >             - - **사용 예시**: `npx shadcn@latest add button` → Button 컴포넌트가 내 프로젝트 코드로 추가됨
> >              
> >               - #### 9. table (TanStack Table)
> >               - - **설명**: 데이터 테이블 도구. 엑셀처럼 생긴 표(테이블)를 만들 때 사용. 정렬, 필터, 페이지 나누기 등이 모두 포함. shadcn-ui의 기본 테이블 도구.
> >                 - - **GitHub URL**: https://github.com/junginsu-make/table
> >                   - - **언어**: TypeScript
> >                     - - **라이선스**: MIT
> >                       - - **사용 예시**: 대용량 데이터 정렬/필터링/페이지네이션이 있는 관리자 테이블
> >                        
> >                         - #### 10. recharts
> >                         - - **설명**: 차트/그래프 도구. 막대 그래프, 선 그래프, 원형 차트 등을 만들 수 있음. shadcn-ui 대시보드 템플릿도 이 도구를 기본으로 사용.
> >                           - - **GitHub URL**: https://github.com/junginsu-make/recharts
> >                             - - **언어**: TypeScript
> >                               - - **라이선스**: MIT
> >                                 - - **사용 예시**: `<LineChart data={data}><Line dataKey="value" /></LineChart>`
> >                                  
> >                                   - #### 11. lucide-icons
> >                                   - - **설명**: 아이콘 모음. 버튼 옆에 붙이는 작은 그림(아이콘)들. shadcn-ui가 기본으로 사용. 쓰레기통, 설정 톱니바퀴, 화살표 등 수천 개의 아이콘.
> >                                     - - **GitHub URL**: https://github.com/junginsu-make/lucide-icons
> >                                       - - **언어**: TypeScript
> >                                         - - **라이선스**: ISC
> >                                           - - **사용 예시**: `import { Trash2, Settings, ArrowRight } from 'lucide-react'`
> >                                            
> >                                             - #### 12. motion (Framer Motion)
> >                                             - - **설명**: 애니메이션 도구. 버튼을 누르면 스르륵 나타나거나, 화면이 부드럽게 전환되는 움직임 효과를 쉽게 넣을 수 있음.
> >                                               - - **GitHub URL**: https://github.com/junginsu-make/motion
> >                                                 - - **언어**: TypeScript
> >                                                   - - **라이선스**: MIT
> >                                                     - - **사용 예시**: `<motion.div animate={{ opacity: 1 }} initial={{ opacity: 0 }}>...</motion.div>`
> >                                                      
> >                                                       - ---
> >
> > ## 🤖 Claude Code / Codex 활용 가이드
> >
> > 이 저장소를 AI에게 제공할 때 아래처럼 말씀하세요:
> >
> > ```
> > 이 GitHub 저장소를 참고해줘:
https://github.com/junginsu-make/frontend-toolkit

README에 있는 12개 레포지토리를 활용해서 [원하는 기능] 을 구현해줘.
```

### 구현 예시

| 원하는 것 | 사용할 레포 |
|-----------|------------|
| 관리자 페이지 만들기 | next-shadcn-dashboard-starter + shadcn/ui + table + recharts |
| 쇼핑몰 만들기 | nextjs-starter-medusa + zustand + query |
| SaaS 서비스 시작하기 | SaaS-Boilerplate |
| 로그인 폼 만들기 | shadcn/ui + react-hook-form + zustand |
| 데이터 시각화 | recharts + query |
| 랜딩 페이지 만들기 | shadcn-landing-page + shadcn/ui + motion + lucide-icons |
| UI 컴포넌트 추가 | shadcn/ui |

---

## 🔗 전체 레포지토리 링크 모음

| 레포 이름 | URL | 분류 |
|-----------|-----|------|
| SaaS-Boilerplate | https://github.com/junginsu-make/SaaS-Boilerplate | 템플릿 |
| next-shadcn-dashboard-starter | https://github.com/junginsu-make/next-shadcn-dashboard-starter | 템플릿 |
| nextjs-starter-medusa | https://github.com/junginsu-make/nextjs-starter-medusa | 템플릿 |
| shadcn-landing-page | https://github.com/junginsu-make/shadcn-landing-page | 템플릿 |
| zustand | https://github.com/junginsu-make/zustand | 상태관리 |
| query | https://github.com/junginsu-make/query | 데이터패칭 |
| react-hook-form | https://github.com/junginsu-make/react-hook-form | 폼관리 |
| shadcn/ui | https://github.com/shadcn-ui/ui | UI (핵심) |
| table | https://github.com/junginsu-make/table | UI |
| recharts | https://github.com/junginsu-make/recharts | UI |
| lucide-icons | https://github.com/junginsu-make/lucide-icons | UI |
| motion | https://github.com/junginsu-make/motion | UI |
