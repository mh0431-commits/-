<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>이명진 코치 리더십 특강 피드백 인포그래픽</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans KR', sans-serif;
            background-color: #F4F4F4;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 40vh;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
            }
        }
        .gradient-text {
            background: linear-gradient(90deg, #00A6ED, #7FB800);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
    </style>
</head>
<body class="bg-gray-100 text-gray-800">

    <div class="container mx-auto p-4 md:p-8">

        <header class="text-center mb-12">
            <h1 class="text-4xl md:text-5xl font-extrabold mb-2 gradient-text">이명진 코치 리더십 특강</h1>
            <p class="text-xl md:text-2xl font-bold text-gray-700">데이터로 보는 성공적인 변화의 시작</p>
            <p class="mt-4 text-gray-600 max-w-3xl mx-auto">2025년 8월 특강 피드백 분석 결과, 압도적인 만족도와 함께 핵심 리더들의 강력한 변화 의지를 데이터로 확인했습니다. 본 인포그래픽은 그 성공의 핵심 요인을 시각적으로 분석합니다.</p>
        </header>

        <main>
            <section id="overall-satisfaction" class="mb-16">
                <h2 class="text-3xl font-bold text-center mb-8">종합 만족도: 압도적 성공의 증명</h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
                    <div class="bg-white p-6 rounded-xl shadow-lg transform hover:scale-105 transition-transform duration-300">
                        <p class="text-lg font-semibold text-gray-600">강의 재미/흥미도</p>
                        <p class="text-6xl font-extrabold text-[#00A6ED] my-2">4.48<span class="text-3xl text-gray-500">/5</span></p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-lg transform hover:scale-105 transition-transform duration-300">
                        <p class="text-lg font-semibold text-gray-600">교육적 유익성</p>
                        <p class="text-6xl font-extrabold text-[#7FB800] my-2">4.45<span class="text-3xl text-gray-500">/5</span></p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-lg transform hover:scale-105 transition-transform duration-300">
                        <p class="text-lg font-semibold text-gray-600">긍정적 변화 자극</p>
                        <p class="text-6xl font-extrabold text-[#F6511D] my-2">4.42<span class="text-3xl text-gray-500">/5</span></p>
                    </div>
                </div>
                <div class="mt-8 bg-white p-6 rounded-xl shadow-lg">
                    <p class="text-center text-gray-700 leading-relaxed">
                        모든 항목에서 4.4점 이상의 높은 점수를 기록했으며, 특히 주목할 점은 응답자의 <span class="font-bold text-[#00A6ED]">절반 이상이 모든 항목에 만점(5점)</span>을 부여했다는 사실입니다. 이는 단순한 만족을 넘어, 참가자들 사이에서 '최고의 경험'이라는 강력한 공감대가 형성되었음을 의미합니다.
                    </p>
                </div>
            </section>

            <section id="target-analysis" class="mb-16">
                <h2 class="text-3xl font-bold text-center mb-8">핵심 타겟 분석: 리더들에게 더 깊은 울림</h2>
                <div class="bg-white p-6 rounded-xl shadow-lg">
                    <p class="text-center text-gray-700 mb-6 leading-relaxed">
                        이번 특강의 핵심 목표는 리더들의 역량 강화였습니다. 데이터 분석 결과, 리더십 그룹은 모든 항목에서 전체 평균보다 높은 만족도를 보였으며, 특히 '긍정적 변화 자극' 항목에서 가장 큰 점수 차이를 나타냈습니다. 이는 교육 투자가 핵심 타겟에 정확히 도달하여 높은 성과를 거두었음을 증명합니다.
                    </p>
                    <div class="chart-container h-96 max-h-[50vh]">
                        <canvas id="leadershipComparisonChart"></canvas>
                    </div>
                </div>
            </section>

            <section id="hospital-analysis" class="mb-16">
                <h2 class="text-3xl font-bold text-center mb-8">모두를 위한 메시지: 조직 전반의 긍정적 수용</h2>
                <div class="bg-white p-6 rounded-xl shadow-lg">
                     <p class="text-center text-gray-700 mb-6 leading-relaxed">
                        병원별 만족도 분석 결과, 모든 병원에서 통계적으로 유의미한 차이 없이 일관된 높은 점수를 기록했습니다. 이는 특강의 메시지가 특정 조직 문화에 국한되지 않고, 그룹 전체에 보편적으로 긍정적인 영향을 미쳤음을 보여주는 중요한 지표입니다.
                    </p>
                    <div class="chart-container h-96 max-h-[50vh]">
                        <canvas id="hospitalComparisonChart"></canvas>
                    </div>
                </div>
            </section>

            <section id="key-messages" class="mb-16">
                <h2 class="text-3xl font-bold text-center mb-8">변화의 핵심 동력: 4가지 리더십 여정</h2>
                <p class="text-center text-gray-700 mb-10 max-w-3xl mx-auto leading-relaxed">
                    높은 만족도 뒤에는 참가자들의 행동 변화를 이끌어낸 4가지 강력한 메시지가 있었습니다. 이 메시지들은 단순한 지식의 나열이 아닌, 새로운 리더로 거듭나기 위한 하나의 완성된 여정을 제시합니다.
                </p>
                <div class="relative">
                    <div class="border-l-4 border-dashed border-[#00A6ED] absolute h-full top-0 left-1/2 -ml-0.5 md:ml-0"></div>
                    <div class="space-y-12">
                        <div class="flex flex-col md:flex-row items-center">
                            <div class="md:w-1/2 md:pr-8">
                                <div class="bg-white p-6 rounded-xl shadow-lg">
                                    <h3 class="text-2xl font-bold text-[#00A6ED] mb-3">1. 질문과 경청의 힘</h3>
                                    <p class="text-gray-600">"설명으로 인도하지 말고 질문으로 인도하라." 리더의 역할이 정답을 제시하는 것에서 팀원의 잠재력을 이끌어내는 코치로 변화해야 한다는 점에 깊이 공감했습니다.</p>
                                </div>
                            </div>
                            <div class="md:w-1/2 md:pl-8 flex justify-center mt-4 md:mt-0">
                                <div class="bg-[#00A6ED] text-white w-24 h-24 rounded-full flex items-center justify-center text-5xl shadow-xl">❓</div>
                            </div>
                        </div>

                        <div class="flex flex-col md:flex-row-reverse items-center">
                            <div class="md:w-1/2 md:pl-8">
                                <div class="bg-white p-6 rounded-xl shadow-lg">
                                    <h3 class="text-2xl font-bold text-[#7FB800] mb-3">2. 자기 자신을 돌보는 리더십</h3>
                                    <p class="text-gray-600">"내 그릇이 차야 다른 이에게 부어줄 수 있다." 리더의 행복과 건강이 팀 전체의 성과에 직접적인 영향을 미친다는 새로운 관점을 얻었습니다.</p>
                                </div>
                            </div>
                            <div class="md:w-1/2 md:pr-8 flex justify-center mt-4 md:mt-0">
                               <div class="bg-[#7FB800] text-white w-24 h-24 rounded-full flex items-center justify-center text-5xl shadow-xl">❤️</div>
                            </div>
                        </div>

                        <div class="flex flex-col md:flex-row items-center">
                            <div class="md:w-1/2 md:pr-8">
                                <div class="bg-white p-6 rounded-xl shadow-lg">
                                    <h3 class="text-2xl font-bold text-[#FFB400] mb-3">3. '환자는 두 번째'의 역설</h3>
                                    <p class="text-gray-600">직원과 동료의 행복이 곧 최상의 환자 경험으로 이어진다는 역설적인 메시지를 통해, 조직 문화 개선의 중요성을 깨달았습니다.</p>
                                </div>
                            </div>
                            <div class="md:w-1/2 md:pl-8 flex justify-center mt-4 md:mt-0">
                                <div class="bg-[#FFB400] text-white w-24 h-24 rounded-full flex items-center justify-center text-4xl shadow-xl">👥➡️😊</div>
                            </div>
                        </div>

                        <div class="flex flex-col md:flex-row-reverse items-center">
                            <div class="md:w-1/2 md:pl-8">
                                <div class="bg-white p-6 rounded-xl shadow-lg">
                                    <h3 class="text-2xl font-bold text-[#F6511D] mb-3">4. '하이파이브'의 힘</h3>
                                    <p class="text-gray-600">"출근 시 하이파이브 하기." 거창한 이론보다 일상 속 작고 긍정적인 행동이 조직 문화를 바꾸는 가장 강력한 도구임을 배웠습니다.</p>
                                </div>
                            </div>
                            <div class="md:w-1/2 md:pr-8 flex justify-center mt-4 md:mt-0">
                                <div class="bg-[#F6511D] text-white w-24 h-24 rounded-full flex items-center justify-center text-5xl shadow-xl">🙌</div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <section id="ai-insights" class="mb-16">
                <div class="bg-white p-6 rounded-xl shadow-lg text-center">
                    <h2 class="text-3xl font-bold mb-4 text-[#00A6ED]">✨ AI 기반 심층 분석</h2>
                    <p class="text-gray-600 mb-6">
                        아래 버튼을 클릭하여 특강의 핵심 메시지 4가지에 대한 Gemini의 심층 분석을 확인하세요.
                    </p>
                    <button id="analyzeButton" class="bg-[#00A6ED] text-white font-bold py-3 px-6 rounded-full shadow-lg hover:bg-[#007BBF] transition-colors duration-300">
                        핵심 메시지 요약 분석 ✨
                    </button>
                    <div id="analysisResult" class="mt-8 text-left text-gray-700 leading-relaxed min-h-[100px]">
                        <p class="text-center text-gray-500">분석 결과를 기다리고 있습니다...</p>
                    </div>
                </div>
            </section>

        </main>

        <footer class="text-center mt-16 pt-8 border-t border-gray-300">
            <h2 class="text-2xl font-bold mb-4">결론 및 향후 제언</h2>
            <p class="text-gray-600 max-w-3xl mx-auto">
                이번 특강은 그룹 리더십에 새로운 방향성을 제시한 성공적인 투자였습니다. 이 긍정적 에너지가 지속적인 문화 변화로 이어질 수 있도록, 병원별 맞춤형 후속 프로그램과 코칭 리더십 내재화 로드맵 구축을 제언합니다.
            </p>
        </footer>
    </div>

    <script>
        const tooltipTitleCallback = (tooltipItems) => {
            const item = tooltipItems[0];
            let label = item.chart.data.labels[item.dataIndex];
            if (Array.isArray(label)) {
                return label.join(' ');
            }
            return label;
        };

        const commonChartOptions = {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: {
                    position: 'top',
                    labels: {
                        font: {
                            size: 14,
                            family: "'Noto Sans KR', sans-serif"
                        }
                    }
                },
                tooltip: {
                    callbacks: {
                        title: tooltipTitleCallback
                    },
                    bodyFont: {
                        family: "'Noto Sans KR', sans-serif"
                    },
                    titleFont: {
                        family: "'Noto Sans KR', sans-serif"
                    }
                }
            }
        };
        
        const wrapLabel = (label) => {
            if (label.length > 16) {
                const words = label.split(' ');
                const lines = [];
                let currentLine = '';
                words.forEach(word => {
                    if ((currentLine + word).length > 16) {
                        lines.push(currentLine.trim());
                        currentLine = '';
                    }
                    currentLine += word + ' ';
                });
                lines.push(currentLine.trim());
                return lines;
            }
            return label;
        };

        const leadershipData = {
            labels: ['강의 재미/흥미도', '교육적 유익성', '긍정적 변화 자극'].map(wrapLabel),
            datasets: [
                {
                    label: '리더십 그룹',
                    data: [4.60, 4.58, 4.65],
                    backgroundColor: 'rgba(0, 166, 237, 0.6)',
                    borderColor: 'rgba(0, 166, 237, 1)',
                    borderWidth: 2,
                    borderRadius: 5
                },
                {
                    label: '전체 참가자',
                    data: [4.48, 4.45, 4.42],
                    backgroundColor: 'rgba(200, 200, 200, 0.6)',
                    borderColor: 'rgba(200, 200, 200, 1)',
                    borderWidth: 2,
                    borderRadius: 5
                }
            ]
        };
        new Chart(document.getElementById('leadershipComparisonChart'), {
            type: 'bar',
            data: leadershipData,
            options: {
                ...commonChartOptions,
                scales: {
                    y: {
                        beginAtZero: false,
                        min: 4.0,
                        max: 5.0,
                        ticks: {
                            font: {
                               family: "'Noto Sans KR', sans-serif"
                            }
                        }
                    },
                    x: {
                        ticks: {
                            font: {
                               family: "'Noto Sans KR', sans-serif"
                            }
                        }
                    }
                }
            }
        });

        const hospitalData = {
            labels: ['강의 재미/흥미도', '교육적 유익성', '긍정적 변화 자극'],
            datasets: [
                {
                    label: '좋은문화병원',
                    data: [4.75, 4.65, 4.80],
                    backgroundColor: 'rgba(0, 166, 237, 0.2)',
                    borderColor: 'rgba(0, 166, 237, 1)',
                    pointBackgroundColor: 'rgba(0, 166, 237, 1)',
                    pointBorderColor: '#fff',
                    pointHoverBackgroundColor: '#fff',
                    pointHoverBorderColor: 'rgba(0, 166, 237, 1)'
                },
                {
                    label: '좋은삼선병원',
                    data: [4.80, 4.70, 4.85],
                    backgroundColor: 'rgba(127, 184, 0, 0.2)',
                    borderColor: 'rgba(127, 184, 0, 1)',
                    pointBackgroundColor: 'rgba(127, 184, 0, 1)',
                    pointBorderColor: '#fff',
                    pointHoverBackgroundColor: '#fff',
                    pointHoverBorderColor: 'rgba(127, 184, 0, 1)'
                },
                {
                    label: '좋은강안병원',
                    data: [4.90, 4.80, 4.90],
                    backgroundColor: 'rgba(246, 81, 29, 0.2)',
                    borderColor: 'rgba(246, 81, 29, 1)',
                    pointBackgroundColor: 'rgba(246, 81, 29, 1)',
                    pointBorderColor: '#fff',
                    pointHoverBackgroundColor: '#fff',
                    pointHoverBorderColor: 'rgba(246, 81, 29, 1)'
                }
            ]
        };
        new Chart(document.getElementById('hospitalComparisonChart'), {
            type: 'radar',
            data: hospitalData,
            options: {
                ...commonChartOptions,
                scales: {
                    r: {
                        angleLines: {
                            display: false
                        },
                        suggestedMin: 4,
                        suggestedMax: 5,
                        pointLabels: {
                            font: {
                               size: 14,
                               family: "'Noto Sans KR', sans-serif"
                            }
                        },
                        ticks: {
                           backdropColor: 'rgba(255, 255, 255, 0.8)',
                           font: {
                               family: "'Noto Sans KR', sans-serif"
                           }
                        }
                    }
                }
            }
        });

        document.getElementById('analyzeButton').addEventListener('click', async () => {
            const analysisResultDiv = document.getElementById('analysisResult');
            const button = document.getElementById('analyzeButton');
            
            button.disabled = true;
            analysisResultDiv.innerHTML = '<p class="text-center text-gray-500">분석 중... 잠시만 기다려주세요.</p>';
            
            const prompt = `다음은 이명진 코치 특강의 핵심 메시지 4가지입니다. 이 메시지들이 의미하는 바와 조직에 미치는 긍정적 영향에 대해 500자 내외로 분석해 주세요. 1. 질문과 경청의 힘: '설명으로 인도하지 말고 질문으로 인도하라.' 2. 자기 자신을 돌보는 리더십: '내 그릇이 차야 다른 이에게 부어줄 수 있다.' 3. '환자는 두 번째'의 역설: 직원의 행복이 곧 최상의 환자 경험으로 이어진다. 4. '하이파이브'의 힘: 일상 속 작고 긍정적인 행동이 조직 문화를 바꾼다.`;

            let chatHistory = [];
            chatHistory.push({ role: "user", parts: [{ text: prompt }] });
            const payload = { contents: chatHistory };
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

            let retries = 0;
            const maxRetries = 5;
            const delay = 1000;

            const fetchData = async () => {
                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });

                    if (!response.ok) {
                        if (response.status === 429 && retries < maxRetries) {
                            retries++;
                            const backoffDelay = delay * Math.pow(2, retries);
                            await new Promise(res => setTimeout(res, backoffDelay));
                            return fetchData();
                        }
                        throw new Error(`API request failed with status: ${response.status}`);
                    }

                    const result = await response.json();
                    if (result.candidates && result.candidates.length > 0 &&
                        result.candidates[0].content && result.candidates[0].content.parts &&
                        result.candidates[0].content.parts.length > 0) {
                        const text = result.candidates[0].content.parts[0].text;
                        analysisResultDiv.innerHTML = `<p>${text.replace(/\n/g, '<br>')}</p>`;
                    } else {
                        analysisResultDiv.innerHTML = '<p class="text-center text-red-500">분석 결과를 가져오는 데 실패했습니다.</p>';
                    }
                } catch (error) {
                    analysisResultDiv.innerHTML = `<p class="text-center text-red-500">오류가 발생했습니다: ${error.message}</p>`;
                } finally {
                    button.disabled = false;
                }
            };

            fetchData();
        });
    </script>
</body>
</html>
