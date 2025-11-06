# Flower.html
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>반도체공학으로 푸는 생태·환경 솔루션</title>
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#22c55e;--muted:#94a3b8;--glass:rgba(255,255,255,0.03)}
    *{box-sizing:border-box;font-family:Inter, Roboto, 'Noto Sans KR', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial}
    body{margin:0;background:linear-gradient(180deg,#071023 0%, #071421 100%);color:#e6eef6;line-height:1.5}
    .wrap{max-width:1100px;margin:32px auto;padding:24px}
    header{display:flex;align-items:center;gap:16px}
    .logo{width:64px;height:64px;border-radius:12px;background:linear-gradient(135deg,#0ea5a9,#60a5fa);display:flex;align-items:center;justify-content:center;font-weight:700}
    h1{margin:0;font-size:1.6rem}
    p.lead{color:var(--muted);margin-top:6px}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:16px;margin-top:20px}
    .card{background:var(--card);padding:16px;border-radius:12px;box-shadow:0 6px 18px rgba(2,6,23,0.6);border:1px solid rgba(255,255,255,0.03)}
    .card h3{margin:4px 0 10px}
    ul{padding-left:18px;margin:8px 0}
    .muted{color:var(--muted);font-size:0.95rem}
    .cta{display:inline-block;margin-top:12px;padding:10px 14px;border-radius:10px;background:linear-gradient(90deg,#10b981,#059669);color:white;text-decoration:none}
    .two-col{display:grid;grid-template-columns:1fr 420px;gap:16px;margin-top:18px}
    @media(max-width:920px){.two-col{grid-template-columns:1fr}}
    .idea-list .meta{color:var(--muted);font-size:0.95rem;margin-bottom:8px}
    .ai-box{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:14px;border-radius:10px}
    label{display:block;margin-top:10px;font-size:0.92rem}
    select,input,textarea{width:100%;padding:10px;margin-top:6px;border-radius:8px;border:1px solid rgba(255,255,255,0.05);background:transparent;color:inherit}
    button{margin-top:10px;padding:10px 12px;border-radius:10px;border:none;background:var(--accent);color:#042018;cursor:pointer}
    footer{margin-top:26px;color:var(--muted);font-size:0.9rem;text-align:center}
    .badge{display:inline-block;padding:6px 8px;border-radius:8px;background:var(--glass);font-weight:600;color:var(--muted);font-size:0.85rem}
    .pill{display:inline-block;background:rgba(255,255,255,0.04);padding:6px 8px;border-radius:999px;font-size:0.85rem}
    .idea-title{display:flex;align-items:center;gap:10px}
    .icon{width:38px;height:38px;border-radius:8px;background:linear-gradient(135deg,#7c3aed,#06b6d4);display:flex;align-items:center;justify-content:center}
    .details{font-size:0.95rem}
    .steps{margin-top:8px}
    .note{margin-top:12px;color:var(--muted);font-size:0.9rem}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo">SE</div>
      <div>
        <h1>반도체공학으로 푸는 생태·환경 문제 — 실용 아이디어와 AI 도구</h1>
        <p class="lead">반도체 기술(센서, 전력소자, 엣지 AI, 재활용 설계 등)을 활용한 환경 솔루션 아이디어와, AI를 활용해 바로 사용할 수 있는 웹페이지 템플릿입니다. 아래에서 아이디어를 보고, AI 도구로 구현 계획을 자동으로 생성해보세요.</p>
      </div>
    </header>

    <div style="margin-top:18px" class="two-col">
      <main>
        <section class="card">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <div>
              <div class="badge">대학·연구실 / 스타트업용</div>
              <h2 style="margin:6px 0 0">핵심 아이디어 모음</h2>
              <div class="muted">반도체공학 관점에서 빠르게 실행 가능한 6가지 접근</div>
            </div>
            <div class="pill">AI 보조 템플릿 포함</div>
          </div>

          <div class="grid idea-list" style="margin-top:14px">

            <div class="card">
              <div class="idea-title">
                <div class="icon">S</div>
                <h3>1. 에너지 하베스팅 저전력 센서 네트워크</h3>
              </div>
              <div class="meta">목적: 장기 환경 모니터링(수질·대기·토양)</div>
              <div class="details">
                <ul>
                  <li>초저전력 CMOS 센서 + 에너지 하베스팅(열, 태양, 진동)</li>
                  <li>LoRa/지그비 등 저전력 통신과 엣지 추론(온-칩 신경망)</li>
                  <li>AI로 센서 데이터 이상치 자동 탐지·예측 유지보수</li>
                </ul>
                <div class="note">적합 기술: sub-threshold 회로, 전력 관리 IC, MEMS 센서.</div>
              </div>
            </div>

            <div class="card">
              <div class="idea-title">
                <div class="icon">A</div>
                <h3>2. 농업용 정밀 센싱 + 엣지 AI</h3>
              </div>
              <div class="meta">목적: 물·비료 사용 최적화, 작물 건강 감시</div>
              <div class="details">
                <ul>
                  <li>광·다중분광 CMOS 이미지 센서로 작물 스트레스 감지</li>
                  <li>온-디바이스 추론으로 네트워크 부담 절감, 즉시 제어 신호 출력</li>
                  <li>AI가 급수·비료 스케줄을 예측·자동화</li>
                </ul>
                <div class="note">적합 기술: ISP(이미지 신호 처리) IP, NPU/TPU 경량화.</div>
              </div>
            </div>

            <div class="card">
              <div class="idea-title">
                <div class="icon">P</div>
                <h3>3. 고효율 전력전자(칩)으로 전력 손실 감소</h3>
              </div>
              <div class="meta">목적: 재생에너지·스마트그리드 효율 개선</div>
              <div class="details">
                <ul>
                  <li>GaN/SiC 전력 반도체 기반 인버터·컨버터 설계 최적화</li>
                  <li>온칩 온도·전류 센서 + AI 기반 예측 제어로 효율 극대화</li>
                  <li>모듈화 설계로 유지보수·교체 용이성 개선</li>
                </ul>
                <div class="note">적합 기술: 고전압 공정, 열관리, 패키징 디자인.</div>
              </div>
            </div>

            <div class="card">
              <div class="idea-title">
                <div class="icon">M</div>
                <h3>4. 소형·고감도 오염물 센서 (MEMS/CMOS 통합)</h3>
              </div>
              <div class="meta">목적: 대기오염·수질오염의 실시간 감시</div>
              <div class="details">
                <ul>
                  <li>가스·이온·유기물 검출을 위한 MEMS 마이크로플루이딕스와 CMOS 읽기 회로의 통합</li>
                  <li>센서 칼리브레이션을 위한 AI 기반 보정 모델</li>
                  <li>저비용·대량생산형 칩 설계로 광범위 배포 가능</li>
                </ul>
                <div class="note">적합 기술: MEMS 공정, 시스템-인-패키지(SiP).</div>
              </div>
            </div>

            <div class="card">
              <div class="idea-title">
                <div class="icon">N</div>
                <h3>5. 엣지용 신경가속기(온-칩 AI)로 현장 추론</h3>
              </div>
              <div class="meta">목적: 네트워크 의존성 낮추고 지연·전력 최적화</div>
              <div class="details">
                <ul>
                  <li>환경 예측, 이상 탐지, 데이터 압축을 온디바이스에서 수행</li>
                  <li>하드웨어 친화적 모델(정밀도-전력 트레이드오프)를 자동합성하는 AI툴체인</li>
                </ul>
                <div class="note">적합 기술: 양자화, 프루닝, 하드웨어-소프트웨어 공동설계.</div>
              </div>
            </div>

            <div class="card">
              <div class="idea-title">
                <div class="icon">R</div>
                <h3>6. 반도체 기반 전자폐기물(E-waste) 개선 및 AI 자동 분류</h3>
              </div>
              <div class="meta">목적: 자원 회수율 향상, 유해물질 유출 방지</div>
              <div class="details">
                <ul>
                  <li>모듈 표준화(PCB/패키징)로 재사용·재활용 용이성 확보</li>
                  <li>컴퓨터 비전 기반 자동 분류 로봇(경량화된 온-칩 NPU 포함)</li>
                  <li>소자 재료 데이터베이스와 AI로 재활용 최적 공정 추천</li>
                </ul>
                <div class="note">적합 기술: 표준 커넥터, 재료 계층화 설계.</div>
              </div>
            </div>

          </div>

        </section>

        <section class="card" style="margin-top:14px">
          <h3>AI의 구체적 활용 방법(요약)</h3>
          <ul>
            <li>설계 최적화: 재료·회로 수준에서 최적 파라미터를 ML로 탐색</li>
            <li>데이터 정제 및 캘리브레이션: 센서 드리프트 보정에 ML 모델 사용</li>
            <li>엣지 추론: 에너지 제약 환경에서 경량 모델 자동 변환</li>
            <li>예측 유지보수: 전력장치의 고장 예측으로 라이프사이클 연장</li>
            <li>재활용 자동화: CV + 로봇으로 분류·해체 작업 자동화</li>
          </ul>
          <div class="note">이들 모두 반도체 설계·공정·패키징 관점에서 고려해야 할 요소들이며, AI는 설계·운영·유지보수 전 단계에서 큰 가치를 냅니다.</div>
        </section>

      </main>

      <aside>
        <div class="card ai-box">
          <h3>AI로 구현 계획 자동 생성</h3>
          <div class="muted">아이디어를 고르고 '계획 생성'을 누르면 단계별 실행계획을 제안합니다. (오프라인 샘플 실행 — 실제 AI 호출은 없습니다)</div>
          <label for="idea">아이디어 선택</label>
          <select id="idea">
            <option value="1">에너지 하베스팅 센서 네트워크</option>
            <option value="2">정밀 농업 센서 + 엣지 AI</option>
            <option value="3">고효율 전력전자 칩</option>
            <option value="4">소형 오염물 센서</option>
            <option value="5">엣지 신경가속기</option>
            <option value="6">E-waste 자동 분류</option>
          </select> 

          <label for="role">대상(팀/조직)</label>
          <select id="role">
            <option value="university">대학 연구실</option>
            <option value="startup">스타트업</option>
            <option value="ngo">비영리·지자체</option>
          </select>

          <label for="scope">우선순위 (예산 적음 → 빠른 PoC | 예산 큼 → 산업형)</label>
          <select id="scope">
            <option value="small">PoC (빠름)</option>
            <option value="medium">시범사업</option>
            <option value="large">산업형</option>
          </select>

          <button id="gen">계획 생성</button>

          <div id="plan" style="margin-top:12px;background:rgba(255,255,255,0.02);padding:10px;border-radius:8px;min-height:120px"></div>
        </div>

        <div class="card" style="margin-top:12px">
          <h4>빠른 사용법</h4>
          <ol>
            <li>오른쪽에서 아이디어·대상·우선순위 선택</li>
            <li>"계획 생성" 버튼 클릭</li>
            <li>나온 결과를 팀 회의자료로 복사하거나, 실제 실험 계획서로 발전</li>
          </ol>
          <div class="note">(참고) 실제 제품화 단계에선 규제·안전·환경 영향평가가 필수입니다.</div>
        </div>

      </aside>
    </div>

    <footer>
      이 페이지는 반도체공학 관점의 환경 솔루션 아이디어와, AI 기반으로 빠르게 실행계획을 생성하는 데모를 포함합니다. 파일을 내려받아 수정하고 바로 배포하세요.
    </footer>
  </div>

  <script>
    const plans = {
      '1':{
        title:'에너지 하베스팅 센서 네트워크 — 실행계획',
        small:['1) 요구사항 정의: 모니터링 항목(온도, 습도, pH 등) 선정\n2) 하드웨어 설계: 초저전력 MCU와 에너지 하베스팅 회로 시뮬레이션\n3) 프로토타입: 10개 노드 PoC(LoRa 연결)\n4) 데이터 파이프라인: 엣지 전처리 + 중앙서버 저장\n5) 검증: 3개월 장기 배치 테스트','필요자원: 센서모듈, PMIC, 무선모듈, 소형 태양전지/진동소자','리스크: 에너지 불안정, 센서 드리프트 — AI로 보정']
      },
      '2':{
        title:'정밀 농업 센서 + 엣지 AI — 실행계획',
        small:['1) 타깃 작물·지표 선정(수분, 영양, 병징)\n2) 멀티스펙트럼 센서 설계 및 캘리브레이션\n3) 경량화된 CNN/NAS 모델을 온디바이스로 이식\n4) 시범 포장(50m^2)에서 자동 급수·비료 제어 테스트\n5) 수확량·자원절감 효과 분석','필요자원: 카메라 센서, NPU 탑재 보드, 수력·비료 제어기','리스크: 현장 환경변수, 통신커버리지']
      },
      '3':{
        title:'고효율 전력전자 칩 — 실행계획',
        small:['1) 요구사양 정의(전압·전력·효율 목표)\n2) SiC/GaN 소자 선택 및 패키징 설계\n3) 열해석·EMC 검증\n4) 전력변환 프로토타입 제작 및 벤치 테스트\n5) 그리드 연동 시나리오 시뮬레이션','필요자원: 파워소자, 테스트 랩, 열해석 툴','리스크: 고전압 안전 규제, 비용']
      },
      '4':{
        title:'소형 오염물 센서 — 실행계획',
        small:['1) 타깃 오염물(예:NOx, VOC, 중금속) 선정\n2) MEMS 센서 + CMOS 읽기회로 통합 설계\n3) 보정데이터 수집 및 ML 보정모델 개발\n4) 현장 파일럿(상수도·공장 배출구) 배치\n5) 제품화 검토 및 인증 준비','필요자원: MEMS 공정 접근, 측정장비','리스크: 검출한계, 선택성 문제']
      },
      '5':{
        title:'엣지 신경가속기 — 실행계획',
        small:['1) 목표 애플리케이션 정의(이상탐지·압축 등)\n2) 모델-하드웨어 공동설계: 양자화·프루닝 전략 수립\n3) NPU 칩 아키텍쳐 설계 및 RTL 검증\n4) FPGA 프로토타이핑 후 ASIC 전환 검토\n5) 현장 통합 및 전력/성능 검증','필요자원: RTL 엔지니어, FPGA, EDA 라이선스','리스크: 설계 비용, 일정']
      },
      '6':{
        title:'E-waste 자동 분류 — 실행계획',
        small:['1) 분류 대상 및 분해 정책 정의\n2) 컴퓨터 비전 데이터셋 수집(제품·부품 라벨링)\n3) 경량 CV 모델과 로봇 그리퍼 통합\n4) 시범 공정 라인 운영 및 회수율 분석\n5) 재료 데이터베이스와 AI로 최적 공정 설정','필요자원: 카메라, 컨베이어, 로봇팔, NPU','리스크: 파지 실패, 부품 다양성']
      }
    }

    document.getElementById('gen').addEventListener('click',()=>{
      const idea = document.getElementById('idea').value;
      const role = document.getElementById('role').value;
      const scope = document.getElementById('scope').value;
      const block = document.getElementById('plan');
      const p = plans[idea];
      let header = `<strong>${p.title}</strong><br>`;
      let body = p.small[0].replace(/\\n/g,'<br>') + '<br><br>';
      body += '<strong>대상/우선순위 조정:</strong> ' + (role==='university'? '연구중심, 프로토타이핑 우선' : role==='startup'? '제품화·비즈니스 모델 연계' : '사회적 확산·저비용 배치') + '<br>';
      body += '<strong>스케일링 제안:</strong> ' + (scope==='small'? '3개월 PoC, 10~20개 샘플' : scope==='medium'? '6~12개월 시범운영, 100~500개 단위' : '파일럿→산업형 전환, 인증·규모투자 필요') + '<br><br>';
      body += '<strong>필수 체크리스트</strong>: 비용·규제·안전·환경영향평가 수행';
      block.innerHTML = header + body;
    })
  </script>
</body>
</html>
