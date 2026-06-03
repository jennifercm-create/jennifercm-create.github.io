<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>여름 수영복 인증 카드 메이커</title>
    <style>
        :root {
            --primary-color: #00bcd4;
            --bg-color: #f0f9fa;
            --card-bg: #ffffff;
            --text-color: #333333;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif;
            -webkit-user-select: none;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            padding: 16px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .container {
            width: 100%;
            max-width: 450px;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        h1 {
            text-align: center;
            font-size: 1.4rem;
            color: #007a8c;
            margin-top: 10px;
        }

        /* 수영복 선택 그리드 */
        .section-title {
            font-size: 0.95rem;
            font-weight: bold;
            margin-bottom: 8px;
            color: #555;
        }

        .swimsuit-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 8px;
            background: var(--card-bg);
            padding: 12px;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
        }

        .swimsuit-item {
            aspect-ratio: 1;
            border: 2px solid #eee;
            border-radius: 8px;
            cursor: pointer;
            position: relative;
            overflow: hidden;
            background-color: #f9f9f9;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .swimsuit-item.selected {
            border-color: var(--primary-color);
            background-color: #e0f7fa;
        }

        /* SVG 임시 수영복 아이콘 (서버가 없으므로 더미 이미지를 다채로운 SVG로 대체) */
        .swimsuit-item svg {
            width: 70%;
            height: 70%;
        }

        /* 입력 폼 */
        .input-group {
            background: var(--card-bg);
            padding: 16px;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .input-field {
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .input-field input {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
            outline: none;
            -webkit-user-select: text;
        }

        .input-field input:focus {
            border-color: var(--primary-color);
        }

        /* 미리보기 및 결과 생성 영역 */
        .preview-area {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 12px;
        }

        /* 실제 화면에 보일 고해상도 대응 가상 캔버스 래퍼 */
        #canvas-container {
            width: 100%;
            aspect-ratio: 3 / 4;
            background: #fff;
            border-radius: 16px;
            box-shadow: 0 4px 16px rgba(0,0,0,0.1);
            overflow: hidden;
        }

        canvas {
            width: 100%;
            height: 100%;
            display: block;
        }

        /* 버튼 */
        .btn-submit {
            background: linear-gradient(135deg, #00bcd4, #0097a7);
            color: white;
            border: none;
            padding: 14px;
            border-radius: 8px;
            font-size: 1.1rem;
            font-weight: bold;
            width: 100%;
            box-shadow: 0 4px 12px rgba(0,188,212,0.3);
            transition: transform 0.1s;
        }

        .btn-submit:active {
            transform: scale(0.98);
        }

        .notice {
            font-size: 0.8rem;
            color: #888;
            text-align: center;
            line-height: 1.4;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>SUMMER CARD MAKER</h1>

    <div>
        <div class="section-title">수영복 스타일 선택</div>
        <div class="swimsuit-grid" id="swimsuitGrid"></div>
    </div>

    <div class="input-group">
        <div class="input-field">
            <label class="section-title" for="nickname">닉네임</label>
            <input type="text" id="nickname" placeholder="닉네임을 입력하세요 (최대 8자)" maxlength="8" value="수린이">
        </div>
        <div class="input-field">
            <label class="section-title" for="statement">5글자 한 줄 선언</label>
            <input type="text" id="statement" placeholder="딱 5글자만 입력 가능!" maxlength="5" value="오늘도완수">
        </div>
    </div>

    <div class="preview-area">
        <div id="canvas-container">
            <canvas id="cardCanvas"></canvas>
        </div>
        
        <button class="btn-submit" id="saveBtn">PNG 카드 다운로드</button>
        <p class="notice">※ 모바일 환경에 따라 다운로드가 차단될 경우, 카드를 길게 누르거나 스크린샷을 이용해 주세요.</p>
    </div>
</div>

<script>
    // 다른 서버 자원 없이 독립 구동하기 위해 수영복 12종을 각기 다른 색상의 SVG 데이터로 정의
    const colors = [
        '#FF6B6B', '#4D96FF', '#6BCB77', '#FFD93D', 
        '#FF9F29', '#1A5F7A', '#9A0680', '#00E676',
        '#795548', '#607D8B', '#E91E63', '#3F51B5'
    ];

    // 단순 수영복 형태를 표현하는 가상 SVG 패스 코드
    const swimsuitSvgPath = `<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg"><path d="M30,20 C35,20 38,28 40,35 C43,35 45,32 50,32 C55,32 57,35 60,35 C62,28 65,20 70,20 C75,35 70,60 65,70 C60,75 58,85 55,90 L45,90 C42,85 40,75 35,70 C30,60 25,35 30,20 Z" fill="{COLOR}"/></svg>`;

    let selectedIndex = 0;
    const grid = document.getElementById('swimsuitGrid');

    // 12개 아이템 동적 생성
    for (let i = 0; i < 12; i++) {
        const item = document.createElement('div');
        item.className = `swimsuit-item ${i === 0 ? 'selected' : ''}`;
        item.dataset.index = i;
        
        // 색상별 다채로운 더미 수영복 삽입
        const svgString = swimsuitSvgPath.replace('{COLOR}', colors[i]);
        item.innerHTML = svgString;

        item.addEventListener('click', () => {
            document.querySelector('.swimsuit-item.selected').classList.remove('selected');
            item.classList.add('selected');
            selectedIndex = i;
            drawCard(); // 선택 변경 시 실시간 반영
        });
        grid.appendChild(item);
    }

    // 입력값 변경 시 실시간 반영 이벤트
    document.getElementById('nickname').addEventListener('input', drawCard);
    document.getElementById('statement').addEventListener('input', (e) => {
        // 정확히 5글자가 강제되도록 유도 (글자 수 제한은 하드웨어 키보드 등에서 풀릴 수 있으므로 검증)
        if(e.target.value.length > 5) e.target.value = e.target.value.slice(0, 5);
        drawCard();
    });

    // 캔버스 초기화 및 드로잉 로직
    const canvas = document.getElementById('cardCanvas');
    const ctx = canvas.getContext('2d');

    function drawCard() {
        const nickname = document.getElementById('nickname').value || '닉네임';
        const statement = document.getElementById('statement').value || '오오오오오';

        // 스마트폰 고해상도 대응 크기 설정 (기본 해상도 가로 600px 세로 800px 타겟 기반 스케일링)
        const baseWidth = 600;
        const baseHeight = 800;
        const dpr = window.devicePixelRatio || 1;

        canvas.width = baseWidth * dpr;
        canvas.height = baseHeight * dpr;
        ctx.scale(dpr, dpr);

        // --- 1. 기본 배경 투명/화이트 정의 ---
        ctx.fillStyle = '#FFFFFF';
        ctx.fillRect(0, 0, baseWidth, baseHeight);

        // --- 6. 여름 느낌 프레임 그리기 (그라데이션 및 파도 무늬) ---
        // 상단 바다 느낌 그라데이션 배경
        let skyGrad = ctx.createLinearGradient(0, 0, 0, baseHeight);
        skyGrad.addColorStop(0, '#e0f7fa');
        skyGrad.addColorStop(0.4, '#fffde7');
        skyGrad.addColorStop(1, '#ffffff');
        ctx.fillStyle = skyGrad;
        ctx.fillRect(0, 0, baseWidth, baseHeight);

        // 테두리 프레임 데코레이션 (에메랄드 비치 스타일 마진 테두리)
        ctx.strokeStyle = '#00bcd4';
        ctx.lineWidth = 12;
        ctx.strokeRect(20, 20, baseWidth - 40, baseHeight - 40);
        
        ctx.strokeStyle = '#ffe082';
        ctx.lineWidth = 4;
        ctx.strokeRect(30, 30, baseWidth - 60, baseHeight - 60);

        // 여름 감성 야자수 이파리 데코 가상 포인트 (우상단/좌하단 간략 장식 기하 패턴)
        ctx.fillStyle = 'rgba(0, 188, 212, 0.1)';
        ctx.beginPath();
        ctx.arc(baseWidth, 0, 150, 0, Math.PI * 2);
        ctx.fill();
        ctx.beginPath();
        ctx.arc(0, baseHeight, 120, 0, Math.PI * 2);
        ctx.fill();

        // --- 5. 후그(HOOG) 로고 표시 ---
        // 텍스트 기반 대형 볼드 타이포 형태 로고 구현
        ctx.fillStyle = '#111111';
        ctx.font = 'italic bold 36px "Arial Black", sans-serif';
        ctx.textAlign = 'center';
        ctx.letterSpacing = "6px";
        ctx.fillText('HOOG', baseWidth / 2, 85);
        ctx.letterSpacing = "0px"; // 리셋

        // --- 1. 선택된 수영복 이미지 그리기 (SVG 데이터를 이미지 객체화) ---
        const activeColor = colors[selectedIndex];
        const svgContent = swimsuitSvgPath.replace('{COLOR}', activeColor);
        const blob = new Blob([svgContent], {type: 'image/svg+xml;charset=utf-8'});
        const url = URL.createObjectURL(blob);
        const img = new Image();
        
        img.onload = function() {
            // 중앙에 수영복 배치
            const imgSize = 260;
            const imgX = (baseWidth - imgSize) / 2;
            const imgY = 160;
            
            // 수영복 뒷배경 원형 물방울 효과
            ctx.fillStyle = 'rgba(0, 188, 212, 0.15)';
            ctx.beginPath();
            ctx.arc(baseWidth/2, imgY + imgSize/2, imgSize/2 + 20, 0, Math.PI*2);
            ctx.fill();

            // 이미지 드로잉
            ctx.drawImage(img, imgX, imgY, imgSize, imgSize);
            URL.revokeObjectURL(url); // 메모리 해제

            // --- 2. 닉네임 인쇄 ---
            ctx.fillStyle = '#555555';
            ctx.font = '500 24px "Apple SD Gothic Neo", sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText(nickname, baseWidth / 2, 490);

            // 구분선
            ctx.strokeStyle = '#e0e0e0';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(baseWidth / 2 - 40, 520);
            ctx.lineTo(baseWidth / 2 + 40, 520);
            ctx.stroke();

            // --- 3. 5글자 한 줄 선언 인쇄 (스탬프 느낌 박스형 디자인) ---
            const charBoxSize = 56;
            const startX = (baseWidth - (charBoxSize * 5 + 4 * 10)) / 2;
            const boxY = 560;

            for (let k = 0; k < 5; k++) {
                const char = statement[k] || ' ';
                const currentBoxX = startX + k * (charBoxSize + 10);

                // 각 글자 박스 배경
                ctx.fillStyle = '#00bcd4';
                // 사각형 그리기
                ctx.fillRect(currentBoxX, boxY, charBoxSize, charBoxSize);

                // 각 글자 텍스트
                ctx.fillStyle = '#FFFFFF';
                ctx.font = 'bold 30px "Apple SD Gothic Neo", sans-serif';
                ctx.textBaseline = 'middle';
                ctx.textAlign = 'center';
                ctx.fillText(char, currentBoxX + charBoxSize/2, boxY + charBoxSize/2 + 2);
            }
            ctx.textBaseline = 'baseline'; // 원복

            // 하단 카피라이트 데코
            ctx.fillStyle = '#aaaaaa';
            ctx.font = '12px sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText('© 2026 HOOG CREATIVE. ALL RIGHTS RESERVED.', baseWidth / 2, 740);
        };
        img.src = url;
    }

    // 7. PNG 저장 버튼 기능 구축
    document.getElementById('saveBtn').addEventListener('click', () => {
        // 모바일 기기 자체 인앱 브라우저 다운로드 락을 피하기 위해 최적화된 다운로드 시도 방식 사용
        const dataUrl = canvas.toDataURL('image/png');
        const link = document.createElement('a');
        
        // 파일명 날짜 스탬프 조합 생성
        const dateStr = new Date().toISOString().slice(2, 10).replace(/-/g, '');
        link.download = `hoog-summer-${dateStr}.png`;
        link.href = dataUrl;
        
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
    });

    // 앱 실행 시 최초 1회 즉시 렌더링
    window.onload = () => {
        setTimeout(drawCard, 200); // 폰트 스케일 준비 대기 유도용 타이머 추가
    };
</script>

</body>
</html># jennifercm-create.github.io
