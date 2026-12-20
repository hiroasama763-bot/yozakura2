<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ダイヤグラム・ビルダー Pro</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+JP:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans JP', 'Inter', sans-serif;
        }
        /* カスタムスクロールバー */
        ::-webkit-scrollbar {
            width: 7px;
            height: 7px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.06);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(100, 116, 139, 0.45);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(71, 85, 105, 0.7);
        }
        .diagram-canvas {
            display: block;
            cursor: crosshair;
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-800 antialiased h-screen flex flex-col overflow-hidden select-none">

    <!-- ヘッダーバー -->
    <header class="bg-slate-900 text-white border-b border-slate-800 shadow-md z-30 shrink-0">
        <div class="px-3 sm:px-5 py-2.5 flex flex-wrap items-center justify-between gap-2">
            <!-- アプリ名（常に横並び・折り返し防止） -->
            <div class="flex items-center gap-2 shrink-0">
                <button id="mobileSidebarToggle" onclick="toggleMobileSidebar()" class="lg:hidden p-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 transition active:scale-95" title="サイドバー切替">
                    <i class="fa-solid fa-bars"></i>
                </button>
                <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-sky-400 to-indigo-600 flex items-center justify-center shadow-sm shrink-0">
                    <i class="fa-solid fa-train text-white text-sm"></i>
                </div>
                <div class="flex items-center gap-2 whitespace-nowrap">
                    <span class="font-extrabold text-base sm:text-lg tracking-tight text-white">ダイヤグラム・ビルダー</span>
                    <span class="px-2 py-0.5 text-[10px] font-bold uppercase tracking-wider rounded-full bg-amber-400/20 text-amber-300 border border-amber-400/40">PRO</span>
                </div>
            </div>

            <!-- ツールバーボタン群 -->
            <div class="flex items-center flex-wrap gap-1.5 sm:gap-2">
                <button onclick="openModal('autoGenModal')" class="px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-800 hover:bg-slate-700 text-slate-100 border border-slate-700 transition active:scale-95 flex items-center gap-1.5 whitespace-nowrap">
                    <i class="fa-solid fa-wand-magic-sparkles text-amber-400"></i>
                    <span>自動生成</span>
                </button>
                <button onclick="openTypeModal()" class="px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-800 hover:bg-slate-700 text-slate-100 border border-slate-700 transition active:scale-95 flex items-center gap-1.5 whitespace-nowrap">
                    <i class="fa-solid fa-palette text-pink-400"></i>
                    <span>種別設定</span>
                </button>
                <button onclick="openStationModal()" class="px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-800 hover:bg-slate-700 text-slate-100 border border-slate-700 transition active:scale-95 flex items-center gap-1.5 whitespace-nowrap">
                    <i class="fa-solid fa-location-dot text-emerald-400"></i>
                    <span>駅設定</span>
                </button>
                <button onclick="openTrainModal()" class="px-2.5 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold bg-sky-500 hover:bg-sky-400 text-slate-950 shadow-sm transition active:scale-95 flex items-center gap-1.5 whitespace-nowrap">
                    <i class="fa-solid fa-plus"></i>
                    <span>列車を追加</span>
                </button>
                <button onclick="openExportModal()" class="px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-800 hover:bg-slate-700 text-slate-100 border border-slate-700 transition active:scale-95 flex items-center gap-1.5 whitespace-nowrap">
                    <i class="fa-solid fa-file-export text-cyan-400"></i>
                    <span>出力</span>
                </button>
                <button onclick="openAccountModal()" class="px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-800 hover:bg-slate-700 text-slate-100 border border-slate-700 transition active:scale-95 flex items-center gap-1.5 whitespace-nowrap">
                    <i class="fa-solid fa-user-check text-violet-400"></i>
                    <span id="headerAccountLabel">アカウント</span>
                </button>
                <button onclick="toggleAiChat(true)" class="px-2.5 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold bg-gradient-to-r from-indigo-500 to-purple-600 hover:from-indigo-400 hover:to-purple-500 text-white shadow-sm transition active:scale-95 flex items-center gap-1.5 whitespace-nowrap">
                    <i class="fa-solid fa-robot"></i>
                    <span>AI相談</span>
                </button>
            </div>
        </div>

        <!-- スマホ用ビュー切替バー -->
        <div class="md:hidden flex border-t border-slate-800 bg-slate-950/70 text-xs font-bold">
            <button id="mobileTabDiagram" onclick="setMobileView('diagram')" class="flex-1 py-2 text-center text-sky-400 border-b-2 border-sky-400 transition">
                <i class="fa-solid fa-chart-line mr-1"></i>ダイヤグラム
            </button>
            <button id="mobileTabTrains" onclick="setMobileView('trains')" class="flex-1 py-2 text-center text-slate-400 border-b-2 border-transparent transition">
                <i class="fa-solid fa-list-ul mr-1"></i>列車リスト (<span id="mobileTrainCount">0</span>)
            </button>
        </div>
    </header>

    <!-- メインワークスペース -->
    <div class="flex-1 flex min-h-0 relative overflow-hidden">

        <!-- 左サイドバー：フィルター・表示設定・列車一覧 -->
        <aside id="leftSidebar" class="w-full sm:w-80 lg:w-80 bg-white border-r border-slate-200 flex flex-col shrink-0 z-20 fixed md:static inset-y-0 left-0 top-[94px] md:top-auto transform -translate-x-full md:translate-x-0 transition-transform duration-200 shadow-xl md:shadow-none">
            <!-- 表示時間・ズーム・方向フィルター -->
            <div class="p-3.5 border-b border-slate-200 space-y-3 bg-slate-50/70">
                <div class="flex items-center justify-between">
                    <span class="text-xs font-bold text-slate-500 uppercase tracking-wider">表示時間帯（デフォルト27時）</span>
                    <button onclick="resetViewSettings()" class="text-[11px] font-semibold text-sky-600 hover:text-sky-700">リセット</button>
                </div>
                <div class="grid grid-cols-2 gap-2">
                    <div>
                        <label class="block text-[11px] text-slate-500 mb-0.5">開始時刻 (時)</label>
                        <select id="startHourInput" onchange="updateTimeRange()" class="w-full px-2.5 py-1 text-sm font-semibold bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-sky-500"></select>
                    </div>
                    <div>
                        <label class="block text-[11px] text-slate-500 mb-0.5">終了時刻 (時)</label>
                        <select id="endHourInput" onchange="updateTimeRange()" class="w-full px-2.5 py-1 text-sm font-semibold bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-sky-500"></select>
                    </div>
                </div>

                <!-- ズーム＆方向 -->
                <div class="flex flex-col gap-2 pt-0.5">
                    <div class="flex items-center gap-2 bg-white border border-slate-200 rounded-lg px-2.5 py-1.5">
                        <span class="text-[11px] font-bold text-slate-500 shrink-0">ズーム</span>
                        <input id="zoomSlider" type="range" min="0.6" max="2.4" step="0.05" value="1.0" oninput="setZoom(parseFloat(this.value))" class="flex-1 h-1.5 bg-slate-200 rounded-lg appearance-none cursor-pointer accent-sky-500" title="丸いツマミを左右に動かして拡大・縮小">
                        <span id="zoomLabel" class="w-10 text-right text-xs font-bold text-slate-700 tabular-nums">100%</span>
                    </div>
                    <div class="flex items-center justify-between gap-1 bg-white border border-slate-200 rounded-lg p-1 text-xs font-bold">
                        <button id="dirAllBtn" onclick="setDirectionFilter('all')" class="flex-1 px-2 py-1 rounded-md bg-slate-900 text-white transition">全方向</button>
                        <button id="dirDownBtn" onclick="setDirectionFilter('down')" class="flex-1 px-2 py-1 rounded-md text-slate-600 hover:bg-slate-100 transition">下り</button>
                        <button id="dirUpBtn" onclick="setDirectionFilter('up')" class="flex-1 px-2 py-1 rounded-md text-slate-600 hover:bg-slate-100 transition">上り</button>
                    </div>
                </div>

                <!-- 種別フィルター -->
                <div>
                    <div class="text-[11px] font-bold text-slate-500 mb-1.5">種別フィルター</div>
                    <div id="typeFilterContainer" class="flex flex-wrap gap-1.5"></div>
                </div>
            </div>

            <!-- 列車リストヘッダー -->
            <div class="px-3.5 py-2 border-b border-slate-200 flex items-center justify-between bg-white">
                <span class="text-xs font-bold text-slate-700">列車一覧 (<span id="trainCountLabel">0</span>本)</span>
                <button onclick="clearAllTrains()" class="text-[11px] text-rose-600 hover:text-rose-700 font-semibold">全消去</button>
            </div>

            <!-- 列車カード一覧 -->
            <div id="trainListContainer" class="flex-1 overflow-y-auto p-3 space-y-2.5 bg-slate-50/40"></div>
        </aside>

        <!-- スマホ・タブレット用サイドバー背景オーバーレイ -->
        <div id="sidebarBackdrop" onclick="toggleMobileSidebar(false)" class="hidden fixed inset-0 bg-slate-950/50 z-10 md:hidden"></div>

        <!-- 中央メイン：運行図表（ダイヤグラム）キャンバス -->
        <section id="diagramArea" class="flex-1 flex flex-col min-w-0 bg-slate-200/70 relative overflow-hidden">
            <!-- ダイヤグラム上部ステータスバー -->
            <div class="px-3 sm:px-4 py-2 bg-white border-b border-slate-200 flex flex-wrap items-center justify-between gap-2 text-xs shrink-0">
                <div class="flex items-center gap-2">
                    <span class="font-bold text-slate-800" id="routeTitleDisplay">本線（東京 〜 熱海）</span>
                    <span class="px-2 py-0.5 rounded-full bg-sky-100 text-sky-700 font-semibold" id="timeRangeBadge">05:00 〜 27:00</span>
                </div>
                <div class="text-slate-500 flex items-center gap-3">
                    <span class="hidden sm:inline"><i class="fa-solid fa-circle-info text-sky-500 mr-1"></i>スジや駅をクリックで詳細確認</span>
                    <span id="hoverTimeDisplay" class="font-mono font-bold text-slate-700 bg-slate-100 px-2 py-0.5 rounded">--:--</span>
                </div>
            </div>

            <!-- スクロール可能なキャンバスコンテナ -->
            <div id="canvasScrollContainer" class="flex-1 overflow-auto relative bg-white m-2 sm:m-3 rounded-xl shadow-sm border border-slate-300">
                <canvas id="diagramCanvas" class="diagram-canvas"></canvas>
                <!-- ツールチップ -->
                <div id="diagramTooltip" class="hidden fixed z-50 pointer-events-none bg-slate-900/95 text-white text-xs rounded-xl px-3 py-2 shadow-xl border border-slate-700 max-w-xs"></div>
            </div>
        </section>

        <!-- 右スライドパネル：AIダイヤ相談チャット -->
        <aside id="aiChatPanel" class="hidden fixed inset-y-0 right-0 w-full sm:w-96 bg-white border-l border-slate-200 shadow-2xl z-40 flex flex-col">
            <div class="px-4 py-3 bg-gradient-to-r from-indigo-600 to-purple-700 text-white flex items-center justify-between shrink-0">
                <div class="flex items-center gap-2">
                    <i class="fa-solid fa-robot text-lg"></i>
                    <div>
                        <h2 class="font-bold text-sm">AIダイヤ相談</h2>
                        <p class="text-[10px] text-indigo-100">現在のダイヤ状況を自動共有して分析・提案</p>
                    </div>
                </div>
                <button onclick="toggleAiChat(false)" class="p-1.5 rounded-lg hover:bg-white/15 transition">
                    <i class="fa-solid fa-xmark text-base"></i>
                </button>
            </div>

            <!-- クイック質問 -->
            <div class="p-2.5 bg-indigo-50/70 border-b border-indigo-100 flex flex-wrap gap-1.5 shrink-0">
                <button onclick="sendQuickAiPrompt('現在のダイヤの改善点を3つ教えてください。')" class="text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white hover:bg-indigo-100 text-indigo-700 border border-indigo-200 transition">
                    ダイヤの改善点を提案
                </button>
                <button onclick="sendQuickAiPrompt('優等列車の追い越しや待避をうまく組むためのアドバイスをください。')" class="text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white hover:bg-indigo-100 text-indigo-700 border border-indigo-200 transition">
                    待避・追い越しの最適化
                </button>
                <button onclick="sendQuickAiPrompt('途中駅止まりの列車を有効活用するダイヤ案を教えてください。')" class="text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white hover:bg-indigo-100 text-indigo-700 border border-indigo-200 transition">
                    途中駅止まりの活用案
                </button>
            </div>

            <!-- チャット履歴 -->
            <div id="aiChatMessages" class="flex-1 overflow-y-auto p-3.5 space-y-3 bg-slate-50">
                <div class="bg-white border border-slate-200 rounded-2xl rounded-tl-sm p-3 text-xs sm:text-sm text-slate-700 shadow-sm leading-relaxed">
                    こんにちは！現在の路線・駅・種別・列車ダイヤを踏まえて、ダイヤ改良や運転計画の相談に乗ります。気になることを聞いてくださいね。
                </div>
            </div>

            <!-- 入力フォーム -->
            <form onsubmit="handleAiChatSubmit(event)" class="p-3 border-t border-slate-200 bg-white flex items-center gap-2 shrink-0">
                <input id="aiChatInput" type="text" placeholder="ダイヤについて相談する..." class="flex-1 px-3 py-2 text-sm bg-slate-100 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:bg-white">
                <button type="submit" id="aiSendBtn" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-sm transition active:scale-95 shrink-0">
                    <i class="fa-solid fa-paper-plane"></i>
                </button>
            </form>
        </aside>
    </div>

    <!-- 通知トースト -->
    <div id="toastBanner" class="hidden fixed bottom-5 left-1/2 -translate-x-1/2 z-50 bg-slate-900 text-white text-xs sm:text-sm font-semibold px-4 py-2.5 rounded-full shadow-2xl border border-slate-700 flex items-center gap-2">
        <i class="fa-solid fa-bell text-sky-400"></i>
        <span id="toastMessage"></span>
    </div>

    <!-- モーダル1：列車追加・編集モーダル -->
    <div id="trainModal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 w-full max-w-lg max-h-[92vh] flex flex-col overflow-hidden">
            <div class="px-5 py-3.5 bg-slate-900 text-white flex items-center justify-between shrink-0">
                <h3 id="trainModalTitle" class="font-bold text-base flex items-center gap-2">
                    <i class="fa-solid fa-train text-sky-400"></i>
                    <span>列車を追加</span>
                </h3>
                <button onclick="closeModal('trainModal')" class="text-slate-400 hover:text-white"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>
            <form onsubmit="saveTrainFromModal(event)" class="p-5 overflow-y-auto space-y-4 text-sm">
                <input type="hidden" id="editTrainId">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">運転方向</label>
                        <select id="trainDirectionInput" onchange="populateStationSelects()" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-sky-500">
                            <option value="down">下り</option>
                            <option value="up">上り</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">種別</label>
                        <select id="trainTypeInput" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-sky-500"></select>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">始発時刻</label>
                        <select id="trainStartTimeInput" required class="w-full px-3 py-2 border border-slate-300 rounded-xl font-mono focus:outline-none focus:ring-2 focus:ring-sky-500"></select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">基本番線（手入力可）</label>
                        <div class="flex gap-1.5">
                            <input id="trainPlatformInput" type="text" list="stationPlatformDatalist" placeholder="例: 1" class="flex-1 px-3 py-2 border border-slate-300 rounded-xl font-mono focus:outline-none focus:ring-2 focus:ring-sky-500">
                            <button type="button" onclick="applyBasePlatformToAllStations()" class="px-2.5 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] font-bold shrink-0" title="全駅に一括反映">全駅反映</button>
                        </div>
                        <datalist id="stationPlatformDatalist"></datalist>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">始発駅</label>
                        <select id="trainOriginInput" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-sky-500"></select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">終着駅</label>
                        <select id="trainDestinationInput" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-sky-500"></select>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">速度 (分/km・空欄は種別標準)</label>
                        <input id="trainSpeedInput" type="number" step="0.05" min="0.2" max="5" placeholder="種別標準" class="w-full px-3 py-2 border border-slate-300 rounded-xl font-mono focus:outline-none focus:ring-2 focus:ring-sky-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">停車時間 (分)</label>
                        <input id="trainDwellInput" type="number" step="0.5" min="0" max="30" value="1" class="w-full px-3 py-2 border border-slate-300 rounded-xl font-mono focus:outline-none focus:ring-2 focus:ring-sky-500">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">列車番号</label>
                    <input id="trainNumberInput" type="text" required placeholder="例: 601M" class="w-full px-3 py-2 border border-slate-300 rounded-xl font-mono focus:outline-none focus:ring-2 focus:ring-sky-500">
                </div>

                <div class="space-y-2">
                    <div class="flex items-center justify-between">
                        <label class="text-xs font-bold text-slate-600">駅ごとの発着番線（任意・手入力可）</label>
                    </div>
                    <div id="perStationPlatformList" class="max-h-40 overflow-y-auto space-y-1.5 p-2 bg-slate-50 border border-slate-200 rounded-xl"></div>
                </div>

                <div class="flex justify-end gap-2 pt-2 border-t border-slate-100">
                    <button type="button" onclick="closeModal('trainModal')" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold">キャンセル</button>
                    <button type="submit" class="px-5 py-2 rounded-xl bg-sky-500 hover:bg-sky-400 text-slate-950 font-bold">保存する</button>
                </div>
            </form>
        </div>
    </div>

    <!-- モーダル2：駅設定モーダル -->
    <div id="stationModal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 w-full max-w-3xl max-h-[92vh] flex flex-col overflow-hidden">
            <div class="px-5 py-3.5 bg-slate-900 text-white flex items-center justify-between shrink-0">
                <h3 class="font-bold text-base flex items-center gap-2">
                    <i class="fa-solid fa-location-dot text-emerald-400"></i>
                    <span>駅・番線・ホーム詳細設定</span>
                </h3>
                <button onclick="closeModal('stationModal')" class="text-slate-400 hover:text-white"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>
            <div class="p-5 overflow-y-auto space-y-4 text-sm">
                <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">路線名</label>
                    <input id="routeNameInput" type="text" placeholder="例: 本線（東京 〜 熱海）" class="w-full px-3 py-2 border border-slate-300 rounded-xl font-bold focus:outline-none focus:ring-2 focus:ring-emerald-500">
                </div>
                <div class="flex items-center justify-between">
                    <span class="text-xs font-bold text-slate-600">駅一覧（キロ程順に自動整列）</span>
                    <button type="button" onclick="addStationRow()" class="px-3 py-1.5 rounded-lg bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-200 font-bold text-xs">
                        <i class="fa-solid fa-plus mr-1"></i>駅を追加
                    </button>
                </div>
                <div id="stationEditorList" class="space-y-2.5"></div>
                <div class="flex justify-end gap-2 pt-2 border-t border-slate-100">
                    <button type="button" onclick="closeModal('stationModal')" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold">キャンセル</button>
                    <button type="button" onclick="saveStationsFromModal()" class="px-5 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-white font-bold">適用する</button>
                </div>
            </div>
        </div>
    </div>

    <!-- モーダル3：種別設定モーダル -->
    <div id="typeModal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 w-full max-w-2xl max-h-[92vh] flex flex-col overflow-hidden">
            <div class="px-5 py-3.5 bg-slate-900 text-white flex items-center justify-between shrink-0">
                <h3 class="font-bold text-base flex items-center gap-2">
                    <i class="fa-solid fa-palette text-pink-400"></i>
                    <span>種別・速度設定</span>
                </h3>
                <button onclick="closeModal('typeModal')" class="text-slate-400 hover:text-white"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>
            <div class="p-5 overflow-y-auto space-y-4 text-sm">
                <div class="flex items-center justify-between">
                    <span class="text-xs font-bold text-slate-600">列車種別一覧</span>
                    <button type="button" onclick="addTypeRow()" class="px-3 py-1.5 rounded-lg bg-pink-50 hover:bg-pink-100 text-pink-700 border border-pink-200 font-bold text-xs">
                        <i class="fa-solid fa-plus mr-1"></i>種別を追加
                    </button>
                </div>
                <div id="typeEditorList" class="space-y-3"></div>
                <div class="flex justify-end gap-2 pt-2 border-t border-slate-100">
                    <button type="button" onclick="closeModal('typeModal')" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold">キャンセル</button>
                    <button type="button" onclick="saveTypesFromModal()" class="px-5 py-2 rounded-xl bg-pink-500 hover:bg-pink-400 text-white font-bold">保存する</button>
                </div>
            </div>
        </div>
    </div>

    <!-- モーダル4：パターンダイヤ自動生成モーダル -->
    <div id="autoGenModal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 w-full max-w-lg max-h-[92vh] flex flex-col overflow-hidden">
            <div class="px-5 py-3.5 bg-slate-900 text-white flex items-center justify-between shrink-0">
                <h3 class="font-bold text-base flex items-center gap-2">
                    <i class="fa-solid fa-wand-magic-sparkles text-amber-400"></i>
                    <span>パターンダイヤ自動生成</span>
                </h3>
                <button onclick="closeModal('autoGenModal')" class="text-slate-400 hover:text-white"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>
            <form onsubmit="runAutoGenerate(event)" class="p-5 overflow-y-auto space-y-4 text-sm">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">生成する種別</label>
                        <select id="autoGenTypeInput" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500"></select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">運転方向</label>
                        <select id="autoGenDirInput" onchange="populateAutoGenDestSelect()" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500">
                            <option value="down">下り</option>
                            <option value="up">上り</option>
                            <option value="both">上下両方</option>
                        </select>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">生成開始時刻</label>
                        <select id="autoGenStartInput" required class="w-full px-3 py-2 border border-slate-300 rounded-xl font-mono focus:outline-none focus:ring-2 focus:ring-amber-500"></select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">生成終了時刻</label>
                        <select id="autoGenEndInput" required class="w-full px-3 py-2 border border-slate-300 rounded-xl font-mono focus:outline-none focus:ring-2 focus:ring-amber-500"></select>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">運転間隔（分）</label>
                        <div class="flex flex-wrap items-center gap-2">
                            <input id="autoGenIntervalInput" type="number" min="5" max="120" value="20" class="w-20 px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500 disabled:bg-slate-100 disabled:text-slate-400">
                            <label class="inline-flex items-center gap-1.5 text-xs font-bold text-amber-700 bg-amber-50 border border-amber-200 px-2.5 py-2 rounded-xl cursor-pointer shrink-0">
                                <input id="autoGenIntervalAuto" type="checkbox" onchange="toggleAutoGenIntervalInput()" class="rounded text-amber-500 focus:ring-amber-500">
                                <span>おまかせ</span>
                            </label>
                            <label class="inline-flex items-center gap-1.5 text-xs font-bold text-purple-700 bg-purple-50 border border-purple-200 px-2.5 py-2 rounded-xl cursor-pointer shrink-0">
                                <input id="autoGenIntervalIrregular" type="checkbox" onchange="toggleAutoGenIntervalInput()" class="rounded text-purple-500 focus:ring-purple-500">
                                <span>不規則</span>
                            </label>
                        </div>
                        <div id="autoGenIrregularRangeBox" class="hidden mt-2 flex items-center gap-2 text-xs text-slate-600">
                            <span class="font-bold text-purple-700">間隔範囲:</span>
                            <input id="autoGenMinIntervalInput" type="number" min="3" max="120" value="8" class="w-16 px-2 py-1 border border-purple-300 rounded-lg font-mono text-center">
                            <span>〜</span>
                            <input id="autoGenMaxIntervalInput" type="number" min="5" max="180" value="35" class="w-16 px-2 py-1 border border-purple-300 rounded-lg font-mono text-center">
                            <span>分</span>
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">終着駅（複数選択可・途中駅止まり）</label>
                        <div id="autoGenDestContainer" class="max-h-36 overflow-y-auto p-2 bg-slate-50 border border-slate-300 rounded-xl space-y-1.5"></div>
                        <p class="text-[10px] text-slate-400 mt-1">※ 複数選ぶと、順番に各駅止まりとして生成します</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 items-end">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">発着番線</label>
                        <select id="autoGenPlatformInput" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500"></select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">路線構成（追い抜き制御）</label>
                        <select id="autoGenTrackTypeInput" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500">
                            <option value="double" selected>複線（走行中の追い抜きなし）</option>
                            <option value="quadruple">複々線以上（走行中の追い抜き可）</option>
                        </select>
                    </div>
                </div>

                <!-- AI相談で記憶した方針の反映エリア -->
                <div id="aiMemoryAutoGenBox" class="hidden p-3 bg-indigo-50 border border-indigo-200 rounded-xl space-y-2">
                    <div class="flex items-center justify-between gap-2">
                        <label class="inline-flex items-center gap-2 text-xs font-bold text-indigo-800 cursor-pointer">
                            <input id="autoGenUseAiMemory" type="checkbox" checked class="rounded text-indigo-600 focus:ring-indigo-500">
                            <span><i class="fa-solid fa-brain mr-1"></i>AI相談の提案を自動生成に反映（<span id="aiMemoryCount">0</span>件）</span>
                        </label>
                        <button type="button" onclick="clearAiMemories()" class="text-[10px] font-bold text-rose-600 hover:text-rose-700">記憶をクリア</button>
                    </div>
                    <div id="aiMemoryPreviewList" class="text-[11px] text-indigo-700 max-h-20 overflow-y-auto space-y-1"></div>
                </div>

                <label class="inline-flex items-center gap-2 px-3 py-2 bg-slate-50 border border-slate-200 rounded-xl text-xs font-bold text-slate-700 cursor-pointer">
                    <input id="autoGenClearExisting" type="checkbox" class="rounded text-rose-500 focus:ring-rose-500">
                    <span>既存の列車を消して生成</span>
                </label>

                <div class="flex justify-end gap-2 pt-2 border-t border-slate-100">
                    <button type="button" onclick="closeModal('autoGenModal')" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold">キャンセル</button>
                    <button type="submit" class="px-5 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold">自動生成する</button>
                </div>
            </form>
        </div>
    </div>

    <!-- モーダル5：出力（ダイヤグラム画像・CSV運用表）モーダル -->
    <div id="exportModal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 w-full max-w-2xl max-h-[90vh] flex flex-col overflow-hidden">
            <div class="px-5 py-3.5 bg-slate-900 text-white flex items-center justify-between shrink-0">
                <h3 class="font-bold text-base flex items-center gap-2">
                    <i class="fa-solid fa-file-export text-cyan-400"></i>
                    <span>出力（ダイヤグラム・運用表）</span>
                </h3>
                <button onclick="closeModal('exportModal')" class="text-slate-400 hover:text-white"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>
            <div class="p-5 overflow-y-auto space-y-4 text-sm">
                <!-- ダイヤグラム画像出力 -->
                <div class="p-3.5 bg-slate-50 border border-slate-200 rounded-xl flex flex-wrap items-center justify-between gap-3">
                    <div>
                        <div class="font-bold text-slate-800 flex items-center gap-1.5">
                            <i class="fa-solid fa-image text-sky-500"></i>
                            <span>ダイヤグラム（運行図表）を出力</span>
                        </div>
                        <p class="text-[11px] text-slate-500 mt-0.5">現在表示中のダイヤグラムをPNG画像として保存します。</p>
                    </div>
                    <button type="button" onclick="downloadDiagramImage()" class="px-4 py-2 rounded-xl bg-sky-500 hover:bg-sky-400 text-slate-950 font-bold text-xs flex items-center gap-1.5 shrink-0">
                        <i class="fa-solid fa-download"></i>PNG画像で保存
                    </button>
                </div>

                <!-- 運用表CSV出力 -->
                <div class="space-y-2">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <span class="font-bold text-slate-800 flex items-center gap-1.5">
                            <i class="fa-solid fa-table text-cyan-600"></i>
                            <span>運用表（CSV形式）を出力</span>
                        </span>
                        <div class="flex items-center gap-2">
                            <button type="button" onclick="copyExportText()" class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs">
                                <i class="fa-solid fa-copy mr-1"></i>コピー
                            </button>
                            <button type="button" onclick="downloadExportCsv()" class="px-3 py-1.5 rounded-lg bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-bold text-xs">
                                <i class="fa-solid fa-file-csv mr-1"></i>CSVで保存
                            </button>
                            <button type="button" onclick="exportSchedulePdf()" class="px-3 py-1.5 rounded-lg bg-rose-500 hover:bg-rose-400 text-white font-bold text-xs">
                                <i class="fa-solid fa-file-pdf mr-1"></i>PDFで出力
                            </button>
                        </div>
                    </div>
                    <textarea id="exportCsvTextarea" rows="10" readonly class="w-full p-3 text-xs font-mono bg-slate-900 text-emerald-300 rounded-xl border border-slate-700 focus:outline-none"></textarea>
                </div>

                <!-- 運用表CSV読み込み（再編集用） -->
                <div class="p-3.5 bg-emerald-50 border border-emerald-200 rounded-xl space-y-2.5">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <div class="font-bold text-emerald-900 flex items-center gap-1.5">
                                <i class="fa-solid fa-file-import text-emerald-600"></i>
                                <span>CSVファイルを読み込んで再編集</span>
                            </div>
                            <p class="text-[11px] text-emerald-700 mt-0.5">以前このアプリで保存した運用表CSVを選択して復元します。</p>
                        </div>
                        <label class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs flex items-center gap-1.5 cursor-pointer shrink-0 transition">
                            <i class="fa-solid fa-upload"></i>CSVを選択
                            <input id="importCsvFileInput" type="file" accept=".csv,text/csv" onchange="handleImportCsvFile(event)" class="hidden">
                        </label>
                    </div>
                    <label class="inline-flex items-center gap-2 text-xs font-semibold text-emerald-800 cursor-pointer">
                        <input id="importCsvReplaceExisting" type="checkbox" checked class="rounded text-emerald-600 focus:ring-emerald-500">
                        <span>現在の列車を消してCSVの内容で上書きする（オフで追記）</span>
                    </label>
                </div>

                <!-- OuDiaSecond (.oud2) 入出力 -->
                <div class="p-3.5 bg-indigo-50 border border-indigo-200 rounded-xl space-y-2.5">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <div class="font-bold text-indigo-900 flex items-center gap-1.5">
                                <i class="fa-solid fa-train-track text-indigo-600"></i>
                                <span>OuDiaSecond (.oud2) 入出力</span>
                            </div>
                            <p class="text-[11px] text-indigo-700 mt-0.5">路線・駅・種別・全列車の時刻を .oud2 形式で保存／読み込んで再編集できます。</p>
                        </div>
                        <div class="flex items-center gap-2 shrink-0">
                            <button type="button" onclick="downloadOud2File()" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-xs flex items-center gap-1.5 transition">
                                <i class="fa-solid fa-download"></i>.oud2で保存
                            </button>
                            <label class="px-3.5 py-2 rounded-xl bg-white hover:bg-indigo-100 text-indigo-700 border border-indigo-300 font-bold text-xs flex items-center gap-1.5 cursor-pointer transition">
                                <i class="fa-solid fa-upload"></i>.oud2を読み込む
                                <input id="importOud2FileInput" type="file" accept=".oud2,.oud,text/plain" onchange="handleImportOud2File(event)" class="hidden">
                            </label>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- モーダル6：アカウント・クラウド保存モーダル -->
    <div id="accountModal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 w-full max-w-xl max-h-[90vh] flex flex-col overflow-hidden">
            <div class="px-5 py-3.5 bg-slate-900 text-white flex items-center justify-between shrink-0">
                <h3 class="font-bold text-base flex items-center gap-2">
                    <i class="fa-solid fa-user-check text-violet-400"></i>
                    <span>アカウント・保存データ管理</span>
                </h3>
                <button type="button" onclick="closeModal('accountModal')" class="text-slate-400 hover:text-white"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>
            <div class="p-5 overflow-y-auto space-y-4 text-sm">
                <div class="p-3.5 bg-violet-50 border border-violet-200 rounded-xl space-y-2.5">
                    <div class="text-xs font-bold text-violet-800">アカウント設定（クラウド＆ブラウザ保存）</div>
                    <div class="text-[11px] text-slate-600 bg-white border border-violet-200 rounded-lg px-2.5 py-2 space-y-1">
                        <div class="flex items-center justify-between gap-2">
                            <span class="font-bold text-slate-700">クラウド接続状態:</span>
                            <span id="cloudStatusBadge" class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-slate-200 text-slate-700">接続待機中...</span>
                        </div>
                        <div class="text-[10px] text-slate-500 break-all">
                            ユーザーID: <span id="cloudUserIdDisplay" class="font-mono font-bold text-violet-700">未認証</span>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div>
                            <label class="block text-[11px] text-slate-600 mb-0.5">ニックネーム</label>
                            <input id="accountNameInput" type="text" placeholder="例: ダイヤ太郎" class="w-full px-3 py-1.5 bg-white border border-slate-300 rounded-lg text-sm">
                        </div>
                        <div>
                            <label class="block text-[11px] text-slate-600 mb-0.5">アカウントID</label>
                            <input id="accountIdInput" type="text" placeholder="例: rider_01" class="w-full px-3 py-1.5 bg-white border border-slate-300 rounded-lg text-sm font-mono">
                        </div>
                    </div>
                    <button type="button" onclick="saveAccountProfile()" class="px-3.5 py-1.5 rounded-lg bg-violet-600 hover:bg-violet-500 text-white font-bold text-xs">
                        アカウントを適用
                    </button>
                </div>

                <div class="space-y-2">
                    <label class="block text-xs font-bold text-slate-700">現在のダイヤを名前をつけて保存</label>
                    <div class="flex gap-2">
                        <input id="saveSlotNameInput" type="text" placeholder="例: 平日朝ラッシュ案" class="flex-1 px-3 py-2 border border-slate-300 rounded-xl text-sm">
                        <button type="button" onclick="saveCurrentDiagramSlot()" class="px-4 py-2 rounded-xl bg-sky-500 hover:bg-sky-400 text-slate-950 font-bold text-xs shrink-0">
                            保存する
                        </button>
                    </div>
                </div>

                <div class="space-y-2">
                    <div class="text-xs font-bold text-slate-700">保存済みダイヤ一覧</div>
                    <div id="savedSlotsContainer" class="space-y-2 max-h-48 overflow-y-auto"></div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // ==========================================
        // 1. アプリケーション状態・初期データ
        // ==========================================
        const state = {
            routeName: '本線（東京 〜 熱海）',
            stations: [
                { id: 'st1', name: '東京', km: 0.0 },
                { id: 'st2', name: '品川', km: 6.8 },
                { id: 'st3', name: '川崎', km: 18.2 },
                { id: 'st4', name: '横浜', km: 28.8 },
                { id: 'st5', name: '大船', km: 46.5 },
                { id: 'st6', name: '藤沢', km: 51.1 },
                { id: 'st7', name: '小田原', km: 83.9 },
                { id: 'st8', name: '熱海', km: 104.6 }
            ],
            trainTypes: [
                { id: 'local', name: '普通', color: '#2563eb', minPerKm: 1.25, stopsAll: true, stopStationIds: [] },
                { id: 'rapid', name: '快速', color: '#16a34a', minPerKm: 1.00, stopsAll: false, stopStationIds: ['st1', 'st2', 'st4', 'st5', 'st7', 'st8'] },
                { id: 'ltd_exp', name: '特急', color: '#dc2626', minPerKm: 0.72, stopsAll: false, stopStationIds: ['st1', 'st4', 'st7', 'st8'] }
            ],
            trains: [],
            startHour: 5,
            endHour: 27,
            zoom: 1.0,
            directionFilter: 'all',
            typeFilter: 'all',
            account: {
                name: 'ゲスト運転士',
                id: 'guest_01'
            },
            savedSlots: [],
            aiMemories: [],
            hoveredTrain: null
        };

        const STORAGE_KEY = 'diagram_builder_pro_v1';

        function normalizeStation(st, idx = 0) {
            const rawPlatforms = Array.isArray(st.platforms)
                ? st.platforms.map(p => String(p).trim()).filter(Boolean)
                : (typeof st.platforms === 'string' && st.platforms.trim()
                    ? st.platforms.split(/[,、\s]+/).map(p => p.trim()).filter(Boolean)
                    : ['1', '2']);

            return {
                id: st.id || `st_${idx + 1}`,
                name: st.name || `駅${idx + 1}`,
                km: typeof st.km === 'number' && !Number.isNaN(st.km) ? st.km : parseFloat(st.km) || 0,
                canOvertake: Boolean(st.canOvertake),
                isMajor: Boolean(st.isMajor),
                platforms: rawPlatforms.length > 0 ? rawPlatforms : ['1', '2'],
                note: typeof st.note === 'string' ? st.note : ''
            };
        }

        function getStationPlatforms(stationIdx) {
            const st = state.stations[stationIdx];
            if (!st) return ['1', '2'];
            if (Array.isArray(st.platforms) && st.platforms.length > 0) return st.platforms;
            return ['1', '2'];
        }

        function createInitialTrains() {
            return [
                { id: 'tr1', number: '601M', direction: 'down', typeId: 'ltd_exp', startMinutes: 6 * 60 + 0, originIdx: 0, destIdx: 7, minPerKm: null, dwellMin: 1, platform: '1' },
                { id: 'tr2', number: '603M', direction: 'down', typeId: 'rapid', startMinutes: 6 * 60 + 15, originIdx: 0, destIdx: 7, minPerKm: null, dwellMin: 1, platform: '1' },
                { id: 'tr3', number: '605M', direction: 'down', typeId: 'local', startMinutes: 6 * 60 + 25, originIdx: 0, destIdx: 3, minPerKm: null, dwellMin: 1, platform: '2' },
                { id: 'tr4', number: '607M', direction: 'down', typeId: 'local', startMinutes: 6 * 60 + 45, originIdx: 0, destIdx: 6, minPerKm: null, dwellMin: 1, platform: '2' },
                { id: 'tr5', number: '602M', direction: 'up', typeId: 'ltd_exp', startMinutes: 6 * 60 + 10, originIdx: 7, destIdx: 0, minPerKm: null, dwellMin: 1, platform: '3' },
                { id: 'tr6', number: '604M', direction: 'up', typeId: 'rapid', startMinutes: 6 * 60 + 30, originIdx: 7, destIdx: 0, minPerKm: null, dwellMin: 1, platform: '3' },
                { id: 'tr7', number: '606M', direction: 'up', typeId: 'local', startMinutes: 6 * 60 + 40, originIdx: 3, destIdx: 0, minPerKm: null, dwellMin: 1, platform: '4' }
            ];
        }

        function loadFromStorage() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) {
                    state.trains = createInitialTrains();
                    return;
                }
                const parsed = JSON.parse(raw);
                if (parsed.routeName) state.routeName = parsed.routeName;
                if (Array.isArray(parsed.stations) && parsed.stations.length >= 2) {
                    state.stations = parsed.stations.map((st, i) => normalizeStation(st, i));
                }
                if (Array.isArray(parsed.trainTypes) && parsed.trainTypes.length > 0) state.trainTypes = parsed.trainTypes;
                if (Array.isArray(parsed.trains)) state.trains = parsed.trains;
                else state.trains = createInitialTrains();
                if (typeof parsed.startHour === 'number') state.startHour = parsed.startHour;
                if (typeof parsed.endHour === 'number') state.endHour = parsed.endHour;
                if (typeof parsed.zoom === 'number') state.zoom = parsed.zoom;
                if (parsed.account) state.account = parsed.account;
                if (Array.isArray(parsed.savedSlots)) state.savedSlots = parsed.savedSlots;
                if (Array.isArray(parsed.aiMemories)) state.aiMemories = parsed.aiMemories;
            } catch (e) {
                console.warn('ストレージ読み込み失敗:', e);
                state.trains = createInitialTrains();
            }
        }

        function saveToStorage() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify({
                    routeName: state.routeName,
                    stations: state.stations,
                    trainTypes: state.trainTypes,
                    trains: state.trains,
                    startHour: state.startHour,
                    endHour: state.endHour,
                    zoom: state.zoom,
                    account: state.account,
                    savedSlots: state.savedSlots,
                    aiMemories: state.aiMemories
                }));
            } catch (e) {
                console.warn('ストレージ保存失敗:', e);
            }
        }

        // ==========================================
        // 2. 時刻・スジ計算ユーティリティ
        // ==========================================
        function populateTimeSelect(selectId, selectedValue, stepMin = 5, startHour = 0, endHour = 27) {
            const sel = document.getElementById(selectId);
            if (!sel) return;
            const opts = [];
            for (let m = startHour * 60; m <= endHour * 60; m += stepMin) {
                const label = formatMinutesToTime(m);
                opts.push(`<option value="${label}">${label}</option>`);
            }
            sel.innerHTML = opts.join('');
            if (selectedValue && Array.from(sel.options).some(o => o.value === selectedValue)) {
                sel.value = selectedValue;
            }
        }

        function populateHourRangeSelects() {
            const startSel = document.getElementById('startHourInput');
            const endSel = document.getElementById('endHourInput');
            if (startSel) {
                let html = '';
                for (let h = 0; h <= 26; h++) {
                    html += `<option value="${h}">${String(h).padStart(2, '0')}:00</option>`;
                }
                startSel.innerHTML = html;
                startSel.value = String(state.startHour);
            }
            if (endSel) {
                let html = '';
                for (let h = 1; h <= 30; h++) {
                    html += `<option value="${h}">${String(h).padStart(2, '0')}:00</option>`;
                }
                endSel.innerHTML = html;
                endSel.value = String(state.endHour);
            }
        }

        function parseTimeToMinutes(str) {
            if (!str || typeof str !== 'string') return null;
            const parts = str.trim().split(':');
            if (parts.length !== 2) return null;
            const h = parseInt(parts[0], 10);
            const m = parseInt(parts[1], 10);
            if (Number.isNaN(h) || Number.isNaN(m) || h < 0 || h > 35 || m < 0 || m > 59) return null;
            return h * 60 + m;
        }

        function formatMinutesToTime(totalMin) {
            const clamped = Math.max(0, Math.round(totalMin));
            const h = Math.floor(clamped / 60);
            const m = clamped % 60;
            return `${String(h).padStart(2, '0')}:${String(m).padStart(2, '0')}`;
        }

        function getTypeById(typeId) {
            return state.trainTypes.find(t => t.id === typeId) || state.trainTypes[0] || {
                id: 'local', name: '普通', color: '#2563eb', minPerKm: 1.25, stopsAll: true, stopStationIds: []
            };
        }

        function doesTypeStopAt(typeObj, stationId) {
            if (!typeObj || typeObj.stopsAll) return true;
            return Array.isArray(typeObj.stopStationIds) && typeObj.stopStationIds.includes(stationId);
        }

        // 列車ごとの各駅到着・出発時刻を計算
        function computeTrainSchedule(train) {
            const typeObj = getTypeById(train.typeId);
            const speed = (typeof train.minPerKm === 'number' && train.minPerKm > 0)
                ? train.minPerKm
                : (typeObj.minPerKm || 1.2);
            const dwell = (typeof train.dwellMin === 'number' && train.dwellMin >= 0) ? train.dwellMin : 1;

            const originIdx = Math.max(0, Math.min(state.stations.length - 1, train.originIdx ?? 0));
            const destIdx = Math.max(0, Math.min(state.stations.length - 1, train.destIdx ?? (state.stations.length - 1)));

            const step = originIdx <= destIdx ? 1 : -1;
            const indices = [];
            for (let i = originIdx; step > 0 ? i <= destIdx : i >= destIdx; i += step) {
                indices.push(i);
            }

            const stops = [];
            let currentTime = train.startMinutes;

            indices.forEach((stIdx, pos) => {
                const st = state.stations[stIdx];
                if (pos === 0) {
                    stops.push({
                        stationIdx: stIdx,
                        stationId: st.id,
                        stationName: st.name,
                        km: st.km,
                        arrMin: currentTime,
                        depMin: currentTime,
                        isStop: true
                    });
                } else {
                    const prevSt = state.stations[indices[pos - 1]];
                    const dist = Math.abs(st.km - prevSt.km);
                    const travelMin = dist * speed;
                    const arrMin = currentTime + travelMin;
                    const isLast = pos === indices.length - 1;
                    const isStop = isLast || doesTypeStopAt(typeObj, st.id);
                    const depMin = isLast ? arrMin : (isStop ? arrMin + dwell : arrMin);

                    stops.push({
                        stationIdx: stIdx,
                        stationId: st.id,
                        stationName: st.name,
                        km: st.km,
                        arrMin,
                        depMin,
                        isStop
                    });
                    currentTime = depMin;
                }
            });

            return stops;
        }

        // ==========================================
        // 3. UI描画（フィルター・列車リスト・モーダル）
        // ==========================================
        function showToast(message) {
            const banner = document.getElementById('toastBanner');
            const text = document.getElementById('toastMessage');
            if (!banner || !text) return;
            text.textContent = message;
            banner.classList.remove('hidden');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => {
                banner.classList.add('hidden');
            }, 2600);
        }

        function setDirectionFilter(dir) {
            state.directionFilter = dir;
            ['all', 'down', 'up'].forEach(d => {
                const btn = document.getElementById(`dir${d.charAt(0).toUpperCase() + d.slice(1)}Btn`);
                if (!btn) return;
                if (d === dir) {
                    btn.className = 'px-2 py-1 rounded-md bg-slate-900 text-white transition';
                } else {
                    btn.className = 'px-2 py-1 rounded-md text-slate-600 hover:bg-slate-100 transition';
                }
            });
            renderTrainList();
            resizeAndDraw();
        }

        function setTypeFilter(typeId) {
            state.typeFilter = typeId;
            renderTypeFilterButtons();
            renderTrainList();
            resizeAndDraw();
        }

        function renderTypeFilterButtons() {
            const container = document.getElementById('typeFilterContainer');
            if (!container) return;
            container.innerHTML = '';

            const allBtn = document.createElement('button');
            allBtn.type = 'button';
            allBtn.textContent = 'すべて';
            allBtn.onclick = () => setTypeFilter('all');
            allBtn.className = state.typeFilter === 'all'
                ? 'px-2.5 py-1 rounded-full text-xs font-bold bg-slate-900 text-white transition'
                : 'px-2.5 py-1 rounded-full text-xs font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-100 transition';
            container.appendChild(allBtn);

            state.trainTypes.forEach(t => {
                const active = state.typeFilter === t.id;
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.onclick = () => setTypeFilter(t.id);
                btn.className = 'px-2.5 py-1 rounded-full text-xs font-bold border transition flex items-center gap-1.5';
                btn.style.backgroundColor = active ? t.color : '#ffffff';
                btn.style.color = active ? '#ffffff' : '#334155';
                btn.style.borderColor = active ? t.color : '#cbd5e1';
                btn.innerHTML = `<span class="w-2 h-2 rounded-full" style="background:${active ? '#ffffff' : t.color}"></span>${t.name}`;
                container.appendChild(btn);
            });
        }

        function getFilteredTrains() {
            return state.trains.filter(tr => {
                if (state.directionFilter !== 'all' && tr.direction !== state.directionFilter) return false;
                if (state.typeFilter !== 'all' && tr.typeId !== state.typeFilter) return false;
                return true;
            });
        }

        function renderTrainList() {
            const container = document.getElementById('trainListContainer');
            const countLabel = document.getElementById('trainCountLabel');
            const mobileCount = document.getElementById('mobileTrainCount');
            if (!container) return;

            const filtered = getFilteredTrains();
            if (countLabel) countLabel.textContent = String(filtered.length);
            if (mobileCount) mobileCount.textContent = String(state.trains.length);

            container.innerHTML = '';
            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-8 text-xs text-slate-400">
                        表示対象の列車がありません。<br>「列車を追加」または「自動生成」をお試しください。
                    </div>`;
                return;
            }

            // 種別ごとにグループ化して表示
            const grouped = new Map();
            state.trainTypes.forEach(t => grouped.set(t.id, []));
            filtered.forEach(tr => {
                if (!grouped.has(tr.typeId)) grouped.set(tr.typeId, []);
                grouped.get(tr.typeId).push(tr);
            });

            grouped.forEach((trainsInGroup, typeId) => {
                if (!trainsInGroup || trainsInGroup.length === 0) return;
                const typeObj = getTypeById(typeId);

                const sectionHeader = document.createElement('div');
                sectionHeader.className = 'flex items-center justify-between px-1 pt-1 text-[11px] font-bold text-slate-500';
                sectionHeader.innerHTML = `
                    <span class="flex items-center gap-1.5">
                        <span class="w-2.5 h-2.5 rounded-full" style="background:${typeObj.color}"></span>
                        <span>${typeObj.name}</span>
                    </span>
                    <span>${trainsInGroup.length}本</span>
                `;
                container.appendChild(sectionHeader);

                trainsInGroup.forEach(tr => {
                    container.appendChild(createTrainCard(tr, typeObj));
                });
            });
        }

        function createTrainCard(train, typeObj) {
            const schedule = computeTrainSchedule(train);
            const firstStop = schedule[0];
            const lastStop = schedule[schedule.length - 1];
            const originName = firstStop ? firstStop.stationName : '始発';
            const destName = lastStop ? lastStop.stationName : '終点';

            const isTerminal = train.direction === 'down'
                ? train.destIdx < state.stations.length - 1
                : train.destIdx > 0;

            const card = document.createElement('div');
            card.className = 'bg-white border border-slate-200 hover:border-sky-400 rounded-xl p-2.5 shadow-2xs transition flex items-start justify-between gap-2';

            const infoDiv = document.createElement('div');
            infoDiv.className = 'min-w-0 flex-1';
            infoDiv.innerHTML = `
                <div class="flex items-center gap-1.5 flex-wrap">
                    <span class="font-mono font-extrabold text-xs text-slate-900">${train.number}</span>
                    <span class="px-1.5 py-0.5 rounded text-[10px] font-bold text-white" style="background:${typeObj.color}">${typeObj.name}</span>
                    <span class="text-[10px] font-semibold px-1.5 py-0.5 rounded bg-slate-100 text-slate-600">${train.direction === 'down' ? '下り' : '上り'}</span>
                    ${isTerminal ? '<span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-amber-100 text-amber-800">途中止まり</span>' : ''}
                </div>
                <div class="text-xs font-bold text-slate-700 mt-1 truncate">
                    ${originName} → ${destName}
                </div>
                <div class="text-[11px] font-mono text-slate-500 mt-0.5 flex items-center justify-between gap-2">
                    <span>${firstStop ? formatMinutesToTime(firstStop.depMin) : '--:--'} 〜 ${lastStop ? formatMinutesToTime(lastStop.arrMin) : '--:--'}</span>
                    <span class="px-1.5 py-0.2 rounded bg-sky-50 text-sky-700 border border-sky-200 font-sans font-bold">${train.platform || '1'}番線</span>
                </div>
            `;

            const actionsDiv = document.createElement('div');
            actionsDiv.className = 'flex items-center gap-1 shrink-0';

            const editBtn = document.createElement('button');
            editBtn.type = 'button';
            editBtn.title = '編集';
            editBtn.className = 'p-1.5 rounded-lg text-slate-500 hover:text-sky-600 hover:bg-sky-50 transition';
            editBtn.innerHTML = '<i class="fa-solid fa-pen text-xs"></i>';
            editBtn.onclick = () => openTrainModal(train.id);

            const delBtn = document.createElement('button');
            delBtn.type = 'button';
            delBtn.title = '削除';
            delBtn.className = 'p-1.5 rounded-lg text-slate-500 hover:text-rose-600 hover:bg-rose-50 transition';
            delBtn.innerHTML = '<i class="fa-solid fa-trash text-xs"></i>';
            delBtn.onclick = () => deleteTrain(train.id);

            actionsDiv.appendChild(editBtn);
            actionsDiv.appendChild(delBtn);

            card.appendChild(infoDiv);
            card.appendChild(actionsDiv);
            return card;
        }

        function deleteTrain(trainId) {
            state.trains = state.trains.filter(t => t.id !== trainId);
            saveToStorage();
            renderTrainList();
            resizeAndDraw();
            showToast('列車を削除しました');
        }

        function clearAllTrains() {
            state.trains = [];
            saveToStorage();
            renderTrainList();
            resizeAndDraw();
            showToast('全列車をクリアしました');
        }

        // ==========================================
        // 4. モーダル制御＆フォーム処理
        // ==========================================
        function openModal(modalId) {
            const modal = document.getElementById(modalId);
            if (!modal) return;
            modal.classList.remove('hidden');
            modal.classList.add('flex');

            if (modalId === 'autoGenModal') {
                populateAutoGenSelects();
            }
        }

        function closeModal(modalId) {
            const modal = document.getElementById(modalId);
            if (!modal) return;
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // 列車モーダル
        function getStationPlatformForTrain(train, stationIdx) {
            const base = train.platform || '1';
            if (!train || !train.stationPlatforms || typeof train.stationPlatforms !== 'object') {
                return base;
            }
            const st = state.stations[stationIdx];
            const custom = (st && train.stationPlatforms[st.id]) ?? train.stationPlatforms[String(stationIdx)];
            return (typeof custom === 'string' && custom.trim()) ? custom.trim() : base;
        }

        function updateStationPlatformDatalist() {
            const dl = document.getElementById('stationPlatformDatalist');
            if (!dl) return;
            const pool = new Set(['1', '2', '3', '4']);
            state.stations.forEach(st => (st.platforms || []).forEach(p => pool.add(String(p))));
            dl.innerHTML = Array.from(pool).map(p => `<option value="${p}"></option>`).join('');
        }

        function renderPerStationPlatformInputs(train = null) {
            const container = document.getElementById('perStationPlatformList');
            if (!container) return;

            const originIdx = parseInt(document.getElementById('trainOriginInput')?.value ?? '0', 10);
            const destIdx = parseInt(document.getElementById('trainDestinationInput')?.value ?? String(state.stations.length - 1), 10);
            const basePlatform = (document.getElementById('trainPlatformInput')?.value || '1').trim() || '1';

            const step = originIdx <= destIdx ? 1 : -1;
            const indices = [];
            for (let i = originIdx; step > 0 ? i <= destIdx : i >= destIdx; i += step) {
                indices.push(i);
            }

            const existingMap = (train && train.stationPlatforms && typeof train.stationPlatforms === 'object')
                ? train.stationPlatforms
                : {};

            container.innerHTML = indices.map(stIdx => {
                const st = state.stations[stIdx];
                if (!st) return '';
                const val = existingMap[st.id] ?? existingMap[String(stIdx)] ?? '';
                const candidates = Array.isArray(st.platforms) && st.platforms.length > 0 ? st.platforms.join(', ') : '1, 2';
                return `
                    <div class="flex items-center justify-between gap-2 bg-white border border-slate-200 rounded-lg px-2.5 py-1.5">
                        <div class="min-w-0">
                            <div class="text-xs font-bold text-slate-700 truncate">${st.name}</div>
                            <div class="text-[10px] text-slate-400 truncate">候補: ${candidates}</div>
                        </div>
                        <input type="text"
                            data-station-id="${st.id}"
                            value="${String(val).replace(/"/g, '&quot;')}"
                            placeholder="${basePlatform.replace(/"/g, '&quot;')}"
                            class="w-20 px-2 py-1 text-xs font-mono font-bold text-center bg-slate-50 border border-slate-300 rounded-md focus:outline-none focus:ring-2 focus:ring-sky-500 per-st-platform-input">
                    </div>
                `;
            }).join('');
        }

        function applyBasePlatformToAllStations() {
            const basePlatform = (document.getElementById('trainPlatformInput')?.value || '1').trim() || '1';
            document.querySelectorAll('#perStationPlatformList .per-st-platform-input').forEach(inp => {
                inp.value = basePlatform;
            });
        }

        function populatePlatformSelect(selectedPlatform = '', train = null) {
            updateStationPlatformDatalist();
            const platformInput = document.getElementById('trainPlatformInput');
            if (!platformInput) return;

            const originIdx = parseInt(document.getElementById('trainOriginInput')?.value || '0', 10);
            const originPlats = getStationPlatforms(originIdx);
            platformInput.value = selectedPlatform || originPlats[0] || '1';
            renderPerStationPlatformInputs(train);
        }

        function openTrainModal(trainId = null) {
            const titleEl = document.getElementById('trainModalTitle');
            const typeSelect = document.getElementById('trainTypeInput');
            typeSelect.innerHTML = state.trainTypes.map(t => `<option value="${t.id}">${t.name} (${t.minPerKm}分/km)</option>`).join('');

            const originSel = document.getElementById('trainOriginInput');
            const destSel = document.getElementById('trainDestinationInput');
            originSel.onchange = () => renderPerStationPlatformInputs();
            destSel.onchange = () => renderPerStationPlatformInputs();

            if (trainId) {
                const tr = state.trains.find(x => x.id === trainId);
                if (!tr) return;
                titleEl.querySelector('span').textContent = '列車を編集';
                document.getElementById('editTrainId').value = tr.id;
                document.getElementById('trainNumberInput').value = tr.number;
                document.getElementById('trainDirectionInput').value = tr.direction;
                typeSelect.value = tr.typeId;
                populateTimeSelect('trainStartTimeInput', formatMinutesToTime(tr.startMinutes), 1, 0, 27);
                populateStationSelects(tr.originIdx, tr.destIdx);
                if (document.getElementById('trainSpeedInput')) {
                    document.getElementById('trainSpeedInput').value = tr.minPerKm != null ? tr.minPerKm : '';
                }
                document.getElementById('trainDwellInput').value = tr.dwellMin != null ? tr.dwellMin : 1;
                populatePlatformSelect(tr.platform || '1', tr);
            } else {
                titleEl.querySelector('span').textContent = '列車を追加';
                document.getElementById('editTrainId').value = '';
                const nextNum = `${600 + state.trains.length * 2 + 1}M`;
                document.getElementById('trainNumberInput').value = nextNum;
                document.getElementById('trainDirectionInput').value = 'down';
                typeSelect.value = state.trainTypes[0]?.id || 'local';
                populateTimeSelect('trainStartTimeInput', '07:00', 1, 0, 27);
                populateStationSelects(0, state.stations.length - 1);
                if (document.getElementById('trainSpeedInput')) {
                    document.getElementById('trainSpeedInput').value = '';
                }
                document.getElementById('trainDwellInput').value = 1;
                populatePlatformSelect('1', null);
            }
            openModal('trainModal');
        }

        function populateStationSelects(selectedOrigin = null, selectedDest = null) {
            const dir = document.getElementById('trainDirectionInput').value;
            const originSel = document.getElementById('trainOriginInput');
            const destSel = document.getElementById('trainDestinationInput');

            originSel.innerHTML = state.stations.map((st, idx) => `<option value="${idx}">${st.name} (${st.km}km)</option>`).join('');
            destSel.innerHTML = state.stations.map((st, idx) => `<option value="${idx}">${st.name} (${st.km}km)</option>`).join('');

            if (selectedOrigin !== null && selectedDest !== null) {
                originSel.value = String(selectedOrigin);
                destSel.value = String(selectedDest);
            } else if (dir === 'down') {
                originSel.value = '0';
                destSel.value = String(state.stations.length - 1);
            } else {
                originSel.value = String(state.stations.length - 1);
                destSel.value = '0';
            }
        }

        function saveTrainFromModal(e) {
            e.preventDefault();
            const id = document.getElementById('editTrainId').value;
            const number = document.getElementById('trainNumberInput').value.trim();
            const direction = document.getElementById('trainDirectionInput').value;
            const typeId = document.getElementById('trainTypeInput').value;
            const startMinutes = parseTimeToMinutes(document.getElementById('trainStartTimeInput').value);
            const originIdx = parseInt(document.getElementById('trainOriginInput').value, 10);
            const destIdx = parseInt(document.getElementById('trainDestinationInput').value, 10);
            const speedInputEl = document.getElementById('trainSpeedInput');
            const speedRaw = speedInputEl ? speedInputEl.value.trim() : '';
            const minPerKm = speedRaw === '' ? null : Math.max(0.2, parseFloat(speedRaw));
            const dwellMin = Math.max(0, parseFloat(document.getElementById('trainDwellInput').value) || 0);
            const platform = (document.getElementById('trainPlatformInput')?.value || '1').trim() || '1';

            const stationPlatforms = {};
            document.querySelectorAll('#perStationPlatformList .per-st-platform-input').forEach(inp => {
                const stId = inp.dataset.stationId;
                const val = inp.value.trim();
                if (stId && val) {
                    stationPlatforms[stId] = val;
                }
            });

            if (!number || startMinutes === null) {
                showToast('列車番号または始発時刻（HH:MM）を確認してください');
                return;
            }
            if (originIdx === destIdx) {
                showToast('始発駅と終着駅は別の駅を指定してください');
                return;
            }

            const trainObj = {
                id: id || `tr_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
                number,
                direction,
                typeId,
                startMinutes,
                originIdx,
                destIdx,
                minPerKm,
                dwellMin,
                platform,
                stationPlatforms
            };

            if (id) {
                const idx = state.trains.findIndex(x => x.id === id);
                if (idx >= 0) state.trains[idx] = trainObj;
            } else {
                state.trains.push(trainObj);
            }

            saveToStorage();
            renderTrainList();
            resizeAndDraw();
            closeModal('trainModal');
            showToast(id ? '列車を更新しました' : '列車を追加しました');
        }

        // 駅設定モーダル
        function openStationModal() {
            document.getElementById('routeNameInput').value = state.routeName;
            const list = document.getElementById('stationEditorList');
            list.innerHTML = '';
            state.stations.forEach((st, idx) => addStationRow(normalizeStation(st, idx)));
            openModal('stationModal');
        }

        function moveStationRow(btn, delta) {
            const row = btn.closest('.station-row');
            const list = document.getElementById('stationEditorList');
            if (!row || !list) return;
            const rows = Array.from(list.querySelectorAll('.station-row'));
            const idx = rows.indexOf(row);
            const targetIdx = idx + delta;
            if (targetIdx < 0 || targetIdx >= rows.length) return;
            if (delta < 0) {
                list.insertBefore(row, rows[targetIdx]);
            } else {
                list.insertBefore(row, rows[targetIdx].nextSibling);
            }
        }

        function addStationRow(stData = {}) {
            const list = document.getElementById('stationEditorList');
            const st = normalizeStation(stData, list.children.length);
            const row = document.createElement('div');
            row.className = 'p-2.5 bg-slate-50 border border-slate-200 rounded-xl space-y-2 station-row';
            row.dataset.stationId = st.id;
            row.innerHTML = `
                <div class="flex flex-wrap items-center gap-2">
                    <div class="flex flex-col">
                        <button type="button" onclick="moveStationRow(this, -1)" class="px-1.5 py-0.5 text-[10px] text-slate-500 hover:text-slate-900 hover:bg-slate-200 rounded" title="上へ移動"><i class="fa-solid fa-chevron-up"></i></button>
                        <button type="button" onclick="moveStationRow(this, 1)" class="px-1.5 py-0.5 text-[10px] text-slate-500 hover:text-slate-900 hover:bg-slate-200 rounded" title="下へ移動"><i class="fa-solid fa-chevron-down"></i></button>
                    </div>
                    <input type="text" value="${st.name.replace(/"/g, '&quot;')}" placeholder="駅名" class="flex-1 min-w-[120px] px-3 py-1.5 bg-white border border-slate-300 rounded-lg text-sm font-bold st-name">
                    <input type="number" step="0.1" value="${st.km}" placeholder="km" class="w-24 px-2.5 py-1.5 bg-white border border-slate-300 rounded-lg text-sm font-mono st-km">
                    <span class="text-xs text-slate-500 font-semibold">km</span>
                    <button type="button" onclick="this.closest('.station-row').remove()" class="p-1.5 text-rose-500 hover:bg-rose-50 rounded-lg" title="駅を削除"><i class="fa-solid fa-trash text-xs"></i></button>
                </div>
                <div class="flex flex-wrap items-center gap-3 pl-6 text-xs text-slate-600">
                    <label class="inline-flex items-center gap-1.5 cursor-pointer">
                        <input type="checkbox" ${st.canOvertake ? 'checked' : ''} class="st-overtake rounded text-emerald-600">
                        <span>待避・追い越し可</span>
                    </label>
                    <label class="inline-flex items-center gap-1.5 cursor-pointer">
                        <input type="checkbox" ${st.isMajor ? 'checked' : ''} class="st-major rounded text-sky-600">
                        <span>主要駅（強調線）</span>
                    </label>
                    <label class="inline-flex items-center gap-1.5">
                        <span class="font-semibold text-slate-700">番線:</span>
                        <input type="text" value="${(st.platforms || ['1', '2']).join(',').replace(/"/g, '&quot;')}" placeholder="例: 1,2,3,4" oninput="syncPlatformDetailRows(this.closest('.station-row'))" class="w-28 px-2 py-1 bg-white border border-slate-300 rounded-lg text-xs font-mono st-platforms">
                    </label>
                    <button type="button" onclick="togglePlatformDetailsPanel(this.closest('.station-row'))" class="px-2 py-1 rounded-lg bg-sky-50 hover:bg-sky-100 text-sky-700 border border-sky-200 font-bold text-[11px] transition">
                        <i class="fa-solid fa-layer-group mr-1"></i>ホーム詳細
                    </button>
                    <input type="text" value="${st.note.replace(/"/g, '&quot;')}" placeholder="番線・設備メモ（例: 2面4線）" class="flex-1 min-w-[140px] px-2.5 py-1 bg-white border border-slate-200 rounded-lg text-xs st-note">
                </div>
                <div class="hidden pl-6 pt-1 space-y-1.5 st-platform-details-panel"></div>
            `;
            list.appendChild(row);
            syncPlatformDetailRows(row, st.platformDetails || {});
        }

        function togglePlatformDetailsPanel(row) {
            if (!row) return;
            const panel = row.querySelector('.st-platform-details-panel');
            if (!panel) return;
            syncPlatformDetailRows(row);
            panel.classList.toggle('hidden');
        }

        function collectPlatformDetailsFromRow(row) {
            const details = {};
            if (!row) return details;
            row.querySelectorAll('.plat-detail-item').forEach(item => {
                const platName = item.dataset.platform;
                if (!platName) return;
                details[platName] = {
                    direction: item.querySelector('.plat-dir')?.value || 'both',
                    length: item.querySelector('.plat-length')?.value.trim() || '',
                    canOvertake: Boolean(item.querySelector('.plat-overtake')?.checked),
                    note: item.querySelector('.plat-note')?.value.trim() || ''
                };
            });
            return details;
        }

        function syncPlatformDetailRows(row, initialDetails = null) {
            if (!row) return;
            const panel = row.querySelector('.st-platform-details-panel');
            const platInput = row.querySelector('.st-platforms');
            if (!panel || !platInput) return;

            const currentDetails = initialDetails || collectPlatformDetailsFromRow(row);
            const rawList = platInput.value.split(/[,、\s]+/).map(s => s.trim()).filter(Boolean);
            const platforms = rawList.length > 0 ? rawList : ['1', '2'];

            panel.innerHTML = platforms.map(p => {
                const d = currentDetails[p] || { direction: 'both', length: '', canOvertake: false, note: '' };
                const safeP = String(p).replace(/"/g, '&quot;');
                const safeLen = String(d.length || '').replace(/"/g, '&quot;');
                const safeNote = String(d.note || '').replace(/"/g, '&quot;');
                return `
                    <div class="plat-detail-item flex flex-wrap items-center gap-2 bg-white border border-sky-100 rounded-lg px-2.5 py-1.5 text-xs" data-platform="${safeP}">
                        <span class="px-2 py-0.5 rounded bg-slate-900 text-white font-mono font-bold">${safeP}番線</span>
                        <select class="plat-dir px-2 py-1 bg-slate-50 border border-slate-300 rounded text-[11px] font-semibold">
                            <option value="both" ${d.direction === 'both' ? 'selected' : ''}>上下共用</option>
                            <option value="down" ${d.direction === 'down' ? 'selected' : ''}>下り専用</option>
                            <option value="up" ${d.direction === 'up' ? 'selected' : ''}>上り専用</option>
                        </select>
                        <input type="text" value="${safeLen}" placeholder="有効長 (例: 15両/260m)" class="plat-length w-32 px-2 py-1 bg-slate-50 border border-slate-300 rounded text-[11px]">
                        <label class="inline-flex items-center gap-1 text-[11px] text-slate-600 cursor-pointer">
                            <input type="checkbox" class="plat-overtake rounded" ${d.canOvertake ? 'checked' : ''}>
                            <span>待避可</span>
                        </label>
                        <input type="text" value="${safeNote}" placeholder="ホーム設備・備考 (例: 島式・ホームドア)" class="plat-note flex-1 min-w-[130px] px-2 py-1 bg-slate-50 border border-slate-300 rounded text-[11px]">
                    </div>
                `;
            }).join('');
        }

        function saveStationsFromModal() {
            const routeName = document.getElementById('routeNameInput').value.trim() || '路線';
            const rows = Array.from(document.querySelectorAll('#stationEditorList .station-row'));
            const stations = rows.map((r, i) => {
                const plats = (r.querySelector('.st-platforms')?.value || '1,2')
                    .split(/[,、\s]+/).map(s => s.trim()).filter(Boolean);
                const rawDetails = collectPlatformDetailsFromRow(r);
                const cleanDetails = {};
                (plats.length > 0 ? plats : ['1', '2']).forEach(p => {
                    if (rawDetails[p]) cleanDetails[p] = rawDetails[p];
                });

                return normalizeStation({
                    id: r.dataset.stationId || state.stations[i]?.id || `st_${i + 1}`,
                    name: r.querySelector('.st-name').value.trim() || `駅${i + 1}`,
                    km: parseFloat(r.querySelector('.st-km').value) || 0,
                    canOvertake: Boolean(r.querySelector('.st-overtake')?.checked),
                    isMajor: Boolean(r.querySelector('.st-major')?.checked),
                    platforms: plats.length > 0 ? plats : ['1', '2'],
                    platformDetails: cleanDetails,
                    note: r.querySelector('.st-note')?.value.trim() || ''
                }, i);
            }).sort((a, b) => a.km - b.km);

            if (stations.length < 2) {
                showToast('駅は2つ以上設定してください');
                return;
            }

            state.routeName = routeName;
            state.stations = stations;
            const routeTitleEl = document.getElementById('routeTitleDisplay');
            if (routeTitleEl) routeTitleEl.textContent = state.routeName;

            const maxIdx = state.stations.length - 1;
            state.trains = state.trains.map(tr => ({
                ...tr,
                originIdx: Math.max(0, Math.min(maxIdx, tr.originIdx ?? 0)),
                destIdx: Math.max(0, Math.min(maxIdx, tr.destIdx ?? maxIdx))
            }));

            saveToStorage();
            renderTrainList();
            resizeAndDraw();
            closeModal('stationModal');
            showToast('駅設定を適用しました');
        }

        // 種別設定モーダル
        function openTypeModal() {
            const list = document.getElementById('typeEditorList');
            if (!list) return;
            list.innerHTML = '';
            state.trainTypes.forEach(t => addTypeRow(t));
            openModal('typeModal');
        }

        function addTypeRow(typeData = null) {
            const list = document.getElementById('typeEditorList');
            if (!list) return;
            const idx = list.children.length + 1;
            const t = typeData || {
                id: `type_${Date.now()}_${idx}`,
                name: `種別${idx}`,
                color: '#0284c7',
                minPerKm: 1.0,
                stopsAll: true,
                stopStationIds: []
            };

            const row = document.createElement('div');
            row.className = 'p-3 bg-slate-50 border border-slate-200 rounded-xl space-y-2.5 type-editor-row';
            row.dataset.typeId = t.id;

            const stopBoxesHtml = state.stations.map(st => {
                const checked = t.stopsAll || (Array.isArray(t.stopStationIds) && t.stopStationIds.includes(st.id));
                return `
                    <label class="inline-flex items-center gap-1 px-2 py-1 rounded bg-white border border-slate-200 text-xs cursor-pointer">
                        <input type="checkbox" value="${st.id}" ${checked ? 'checked' : ''} ${t.stopsAll ? 'disabled' : ''} class="stop-st-cb rounded">
                        <span>${st.name}</span>
                    </label>
                `;
            }).join('');

            row.innerHTML = `
                <div class="flex flex-wrap items-center gap-2">
                    <input type="color" value="${t.color}" class="w-9 h-9 p-0.5 rounded-lg border border-slate-300 bg-white cursor-pointer type-color">
                    <input type="text" value="${String(t.name).replace(/"/g, '&quot;')}" placeholder="種別名" class="flex-1 min-w-[110px] px-3 py-1.5 bg-white border border-slate-300 rounded-lg text-sm font-bold type-name">
                    <label class="inline-flex items-center gap-1 text-xs text-slate-600">
                        <span>速度:</span>
                        <input type="number" step="0.05" min="0.2" max="5" value="${t.minPerKm ?? 1.0}" class="w-20 px-2 py-1.5 bg-white border border-slate-300 rounded-lg text-sm font-mono type-speed">
                        <span>分/km</span>
                    </label>
                    <button type="button" onclick="this.closest('.type-editor-row').remove()" class="p-1.5 text-rose-500 hover:bg-rose-50 rounded-lg" title="種別を削除"><i class="fa-solid fa-trash text-xs"></i></button>
                </div>
                <div class="space-y-1.5">
                    <label class="inline-flex items-center gap-1.5 text-xs font-bold text-slate-700 cursor-pointer">
                        <input type="checkbox" ${t.stopsAll ? 'checked' : ''} onchange="toggleTypeStopsAll(this)" class="type-stops-all rounded">
                        <span>全駅停車</span>
                    </label>
                    <div class="flex flex-wrap gap-1.5">${stopBoxesHtml}</div>
                </div>
            `;
            list.appendChild(row);
        }

        function toggleTypeStopsAll(cb) {
            const row = cb.closest('.type-editor-row');
            if (!row) return;
            row.querySelectorAll('.stop-st-cb').forEach(box => {
                box.disabled = cb.checked;
                if (cb.checked) box.checked = true;
            });
        }

        function saveTypesFromModal() {
            const rows = Array.from(document.querySelectorAll('#typeEditorList .type-editor-row'));
            const types = rows.map(r => {
                const stopsAll = r.querySelector('.type-stops-all').checked;
                const stopStationIds = Array.from(r.querySelectorAll('.stop-st-cb:checked')).map(cb => cb.value);
                return {
                    id: r.dataset.typeId,
                    name: r.querySelector('.type-name').value.trim() || '種別',
                    color: r.querySelector('.type-color').value || '#2563eb',
                    minPerKm: Math.max(0.2, parseFloat(r.querySelector('.type-speed').value) || 1.0),
                    stopsAll,
                    stopStationIds
                };
            });

            if (types.length === 0) {
                showToast('種別は1つ以上必要です');
                return;
            }

            state.trainTypes = types;
            const fallbackTypeId = types[0].id;
            state.trains = state.trains.map(tr => ({
                ...tr,
                typeId: types.some(t => t.id === tr.typeId) ? tr.typeId : fallbackTypeId
            }));

            saveToStorage();
            renderTypeFilterButtons();
            renderTrainList();
            resizeAndDraw();
            closeModal('typeModal');
            showToast('種別・速度設定を保存しました');
        }

        // パターンダイヤ自動生成
        function populateAutoGenSelects() {
            const typeSel = document.getElementById('autoGenTypeInput');
            typeSel.innerHTML = `<option value="__ALL__">全種別（順番に混合生成）</option>` +
                state.trainTypes.map(t => `<option value="${t.id}">${t.name}</option>`).join('');

            populateTimeSelect('autoGenStartInput', '06:00', 5, 0, 27);
            populateTimeSelect('autoGenEndInput', '09:00', 5, 0, 27);

            const platSel = document.getElementById('autoGenPlatformInput');
            if (platSel) {
                const allPlats = new Set();
                state.stations.forEach(st => (st.platforms || []).forEach(p => allPlats.add(p)));
                platSel.innerHTML = `<option value="__AUTO__">方向・駅番線から自動割当</option>` +
                    Array.from(allPlats).map(p => `<option value="${p}">${p}番線固定</option>`).join('');
            }
            populateAutoGenDestSelect();
            renderAiMemoryInAutoGen();
        }

        function renderAiMemoryInAutoGen() {
            const box = document.getElementById('aiMemoryAutoGenBox');
            const countEl = document.getElementById('aiMemoryCount');
            const listEl = document.getElementById('aiMemoryPreviewList');
            if (!box || !countEl || !listEl) return;

            const memories = Array.isArray(state.aiMemories) ? state.aiMemories : [];
            if (memories.length === 0) {
                box.classList.add('hidden');
                return;
            }
            box.classList.remove('hidden');
            countEl.textContent = String(memories.length);
            listEl.innerHTML = memories.slice(0, 5).map(m =>
                `<div class="bg-white/80 border border-indigo-100 rounded-lg px-2 py-1 truncate" title="${String(m.text).replace(/"/g, '&quot;')}">・${m.text}</div>`
            ).join('');
        }

        function saveAiMemory(text) {
            const clean = String(text || '').replace(/\s+/g, ' ').trim();
            if (!clean) return;
            if (!Array.isArray(state.aiMemories)) state.aiMemories = [];
            const summary = clean.length > 140 ? clean.slice(0, 140) + '…' : clean;
            state.aiMemories.unshift({
                id: `mem_${Date.now()}`,
                text: summary,
                savedAt: new Date().toLocaleString('ja-JP')
            });
            state.aiMemories = state.aiMemories.slice(0, 10);
            saveToStorage();
            renderAiMemoryInAutoGen();
            showToast('AIの提案を次回以降の自動生成用に記憶しました');
        }

        function clearAiMemories() {
            state.aiMemories = [];
            saveToStorage();
            renderAiMemoryInAutoGen();
            showToast('AI相談の記憶をクリアしました');
        }

        function applyAiMemoriesToAutoGen(config) {
            const useMem = Boolean(document.getElementById('autoGenUseAiMemory')?.checked);
            if (!useMem || !Array.isArray(state.aiMemories) || state.aiMemories.length === 0) {
                return config;
            }
            const combined = state.aiMemories.map(m => m.text).join(' ');
            const updated = { ...config };
            // 間隔の数値提案が含まれている場合は反映（おまかせ・不規則でないとき）
            if (!updated.isAutoInterval && !updated.isIrregularInterval) {
                const match = combined.match(/(\d{1,2})\s*分(?:間隔|ヘッド)/);
                if (match) {
                    const num = parseInt(match[1], 10);
                    if (num >= 5 && num <= 90) updated.manualInterval = num;
                }
            }
            // 「不規則」の提案が含まれる場合
            if (combined.includes('不規則') || combined.includes('ランダム')) {
                updated.isIrregularInterval = true;
            }
            // 「追い抜きなし」「複線」の提案が含まれる場合
            if (combined.includes('追い抜きなし') || combined.includes('追い抜きしない') || combined.includes('複線')) {
                updated.preventOvertake = true;
            }
            return updated;
        }

        function populateAutoGenDestSelect() {
            const dir = document.getElementById('autoGenDirInput').value;
            const container = document.getElementById('autoGenDestContainer');
            if (!container) return;

            let items = [];
            if (dir === 'up') {
                items = state.stations.slice(0, -1).map((st, idx) => ({
                    value: String(idx),
                    label: `${st.name}${idx === 0 ? '（終点）' : '（途中駅止まり）'}`,
                    checked: idx === 0
                })).reverse();
            } else if (dir === 'down') {
                items = state.stations.slice(1).map((st, i) => {
                    const idx = i + 1;
                    return {
                        value: String(idx),
                        label: `${st.name}${idx === state.stations.length - 1 ? '（終点）' : '（途中駅止まり）'}`,
                        checked: idx === state.stations.length - 1
                    };
                });
            } else {
                items.push({
                    value: '__TERMINUS__',
                    label: `各方向の終点まで（下り:${state.stations[state.stations.length - 1]?.name} / 上り:${state.stations[0]?.name}）`,
                    checked: true
                });
                for (let idx = 1; idx < state.stations.length - 1; idx++) {
                    items.push({
                        value: String(idx),
                        label: `${state.stations[idx].name}（上下とも途中駅止まり）`,
                        checked: false
                    });
                }
            }

            container.innerHTML = items.map(item => `
                <label class="flex items-center gap-2 px-2 py-1 rounded-lg bg-white border border-slate-200 hover:border-amber-400 text-xs font-semibold text-slate-700 cursor-pointer">
                    <input type="checkbox" value="${item.value}" ${item.checked ? 'checked' : ''} class="auto-gen-dest-cb rounded text-amber-500 focus:ring-amber-500">
                    <span class="truncate">${item.label}</span>
                </label>
            `).join('');
        }

        function toggleAutoGenIntervalInput() {
            const autoCb = document.getElementById('autoGenIntervalAuto');
            const irregularCb = document.getElementById('autoGenIntervalIrregular');
            const input = document.getElementById('autoGenIntervalInput');
            const rangeBox = document.getElementById('autoGenIrregularRangeBox');
            if (!autoCb || !irregularCb || !input) return;

            if (autoCb.checked && irregularCb.checked) {
                irregularCb.checked = false;
            }
            input.disabled = autoCb.checked || irregularCb.checked;
            if (rangeBox) {
                rangeBox.classList.toggle('hidden', !irregularCb.checked);
            }
        }

        function getAutoIntervalForType(typeObj) {
            if (!typeObj) return 20;
            const name = String(typeObj.name || '');
            if (name.includes('特急')) return 60;
            if (name.includes('快速') || name.includes('急行')) return 30;
            return 15;
        }

        // 駅間走行中の追い抜き（スジ交差）が発生するか判定する
        function hasMidSectionOvertake(candidateTrain, existingTrains) {
            const candSched = computeTrainSchedule(candidateTrain);
            if (candSched.length < 2) return false;

            const MIN_HEADWAY = 1; // 最小運転間隔（分）

            for (const other of existingTrains) {
                if (other.direction !== candidateTrain.direction) continue;
                const otherSched = computeTrainSchedule(other);
                if (otherSched.length < 2) continue;

                // 駅間セグメント同士を比較
                for (let i = 0; i < candSched.length - 1; i++) {
                    const c1 = candSched[i];
                    const c2 = candSched[i + 1];
                    const segKey = `${c1.stationIdx}-${c2.stationIdx}`;

                    for (let j = 0; j < otherSched.length - 1; j++) {
                        const o1 = otherSched[j];
                        const o2 = otherSched[j + 1];
                        if (`${o1.stationIdx}-${o2.stationIdx}` !== segKey) continue;

                        const depDiff = c1.depMin - o1.depMin;
                        const arrDiff = c2.arrMin - o2.arrMin;

                        // 発車順と到着順が逆転、または間隔が近すぎる場合は追い抜き（交差）と判定
                        if (depDiff * arrDiff <= 0 || Math.abs(depDiff) < MIN_HEADWAY || Math.abs(arrDiff) < MIN_HEADWAY) {
                            return true;
                        }
                    }
                }
            }
            return false;
        }

        function runAutoGenerate(e) {
            e.preventDefault();
            const selectedType = document.getElementById('autoGenTypeInput').value;
            const dirMode = document.getElementById('autoGenDirInput').value;
            const startMin = parseTimeToMinutes(document.getElementById('autoGenStartInput').value);
            const endMin = parseTimeToMinutes(document.getElementById('autoGenEndInput').value);
            const isAutoInterval = Boolean(document.getElementById('autoGenIntervalAuto')?.checked);
            const isIrregularInterval = Boolean(document.getElementById('autoGenIntervalIrregular')?.checked);
            const minIrregular = Math.max(3, parseInt(document.getElementById('autoGenMinIntervalInput')?.value, 10) || 8);
            const maxIrregular = Math.max(minIrregular + 1, parseInt(document.getElementById('autoGenMaxIntervalInput')?.value, 10) || 35);
            const manualInterval = Math.max(5, parseInt(document.getElementById('autoGenIntervalInput').value, 10) || 20);
            const selectedDests = Array.from(document.querySelectorAll('#autoGenDestContainer .auto-gen-dest-cb:checked')).map(cb => cb.value);
            const selectedPlatform = document.getElementById('autoGenPlatformInput')?.value || '__AUTO__';
            const trackType = document.getElementById('autoGenTrackTypeInput')?.value || 'double';
            let preventOvertake = trackType !== 'quadruple';
            const clearExisting = document.getElementById('autoGenClearExisting').checked;

            const aiAdjusted = applyAiMemoriesToAutoGen({
                isAutoInterval,
                isIrregularInterval,
                manualInterval,
                preventOvertake
            });
            const finalIsAutoInterval = aiAdjusted.isAutoInterval;
            const finalIsIrregularInterval = aiAdjusted.isIrregularInterval;
            const finalManualInterval = aiAdjusted.manualInterval;
            preventOvertake = aiAdjusted.preventOvertake;

            if (startMin === null || endMin === null || endMin < startMin) {
                showToast('開始時刻・終了時刻を正しく入力してください');
                return;
            }
            if (selectedDests.length === 0) {
                showToast('終着駅を1つ以上選択してください');
                return;
            }

            if (clearExisting) {
                state.trains = [];
            }

            const typePool = selectedType === '__ALL__'
                ? state.trainTypes
                : [getTypeById(selectedType)];

            const dirs = dirMode === 'both' ? ['down', 'up'] : [dirMode];
            let seq = state.trains.length + 1;
            let addedCount = 0;

            let t = startMin;
            let destCursor = 0;
            while (t <= endMin) {
                const typeObj = finalIsIrregularInterval
                    ? typePool[Math.floor(Math.random() * typePool.length)]
                    : typePool[addedCount % typePool.length];
                const stepInterval = finalIsIrregularInterval
                    ? Math.floor(Math.random() * (maxIrregular - minIrregular + 1)) + minIrregular
                    : (finalIsAutoInterval
                        ? (selectedType === '__ALL__' ? 15 : getAutoIntervalForType(typeObj))
                        : finalManualInterval);
                const destRaw = finalIsIrregularInterval
                    ? selectedDests[Math.floor(Math.random() * selectedDests.length)]
                    : selectedDests[destCursor % selectedDests.length];
                destCursor++;

                dirs.forEach(d => {
                    const originIdx = d === 'down' ? 0 : state.stations.length - 1;
                    const actualDestIdx = destRaw === '__TERMINUS__'
                        ? (d === 'down' ? state.stations.length - 1 : 0)
                        : parseInt(destRaw, 10);
                    if (Number.isNaN(actualDestIdx) || originIdx === actualDestIdx) return;

                    const originPlats = getStationPlatforms(originIdx);
                    const autoPlatform = d === 'down'
                        ? originPlats[0]
                        : (originPlats[1] || originPlats[originPlats.length - 1] || '3');
                    const assignedPlatform = selectedPlatform === '__AUTO__' ? autoPlatform : selectedPlatform;

                    let actualStart = t;
                    const candidate = {
                        id: `auto_${Date.now()}_${seq}`,
                        number: `${seq * 10 + (d === 'down' ? 1 : 2)}M`,
                        direction: d,
                        typeId: typeObj.id,
                        startMinutes: actualStart,
                        originIdx,
                        destIdx: actualDestIdx,
                        minPerKm: null,
                        dwellMin: 1,
                        platform: assignedPlatform
                    };

                    // 複線（複々線未満）の場合、駅間走行中の追い抜きが発生しない時刻まで自動で調整
                    if (preventOvertake) {
                        let shift = 0;
                        while (shift <= 120 && hasMidSectionOvertake(candidate, state.trains)) {
                            shift += 1;
                            candidate.startMinutes = actualStart + shift;
                        }
                    }

                    state.trains.push(candidate);
                    seq++;
                    addedCount++;
                });
                t += stepInterval;
            }

            saveToStorage();
            renderTrainList();
            resizeAndDraw();
            closeModal('autoGenModal');
            const modeLabel = finalIsIrregularInterval ? '（不規則ダイヤ）' : (finalIsAutoInterval ? '（間隔おまかせ）' : '');
            const trackLabel = preventOvertake ? '・追い抜きなし' : '・複々線';
            const aiLabel = (document.getElementById('autoGenUseAiMemory')?.checked && state.aiMemories?.length > 0) ? '・AI記憶反映' : '';
            showToast(`${addedCount}本の列車を生成しました${modeLabel}${trackLabel}${aiLabel}`);
        }

        // ==========================================
        // 5. 出力・アカウント保存
        // ==========================================
        function openExportModal() {
            const lines = ['列車番号,種別,方向,番線,始発駅,終着駅,発車時刻,到着時刻'];
            state.trains.forEach(tr => {
                const typeObj = getTypeById(tr.typeId);
                const sched = computeTrainSchedule(tr);
                const first = sched[0];
                const last = sched[sched.length - 1];
                lines.push([
                    tr.number,
                    typeObj.name,
                    tr.direction === 'down' ? '下り' : '上り',
                    tr.platform || '1',
                    first ? first.stationName : '',
                    last ? last.stationName : '',
                    first ? formatMinutesToTime(first.depMin) : '',
                    last ? formatMinutesToTime(last.arrMin) : ''
                ].join(','));
            });
            document.getElementById('exportCsvTextarea').value = lines.join('\n');
            openModal('exportModal');
        }

        function copyExportText() {
            const ta = document.getElementById('exportCsvTextarea');
            if (!ta) return;
            ta.select();
            document.execCommand('copy');
            showToast('CSVをクリップボードにコピーしました');
        }

        function downloadExportCsv() {
            const ta = document.getElementById('exportCsvTextarea');
            if (!ta) return;
            const bom = '\uFEFF';
            const blob = new Blob([bom + ta.value], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            const safeName = (state.routeName || 'diagram').replace(/[\\/:*?"<>|]/g, '_');
            a.href = url;
            a.download = `${safeName}_運用表.csv`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('運用表CSVを保存しました');
        }

        function handleImportCsvFile(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                const text = String(e.target?.result || '');
                importTrainsFromCsv(text);
                event.target.value = '';
            };
            reader.onerror = () => {
                showToast('CSVファイルの読み込みに失敗しました');
                event.target.value = '';
            };
            reader.readAsText(file, 'utf-8');
        }

        function importTrainsFromCsv(csvText) {
            // BOM除去・改行分割
            const cleanText = csvText.replace(/^\uFEFF/, '');
            const lines = cleanText.split(/\r?\n/).map(l => l.trim()).filter(Boolean);
            if (lines.length < 2) {
                showToast('読み込める列車データが見つかりませんでした');
                return;
            }

            const replaceExisting = Boolean(document.getElementById('importCsvReplaceExisting')?.checked);
            const importedTrains = [];

            // 1行目はヘッダー（列車番号,種別,方向,番線,始発駅,終着駅,発車時刻,到着時刻）としてスキップ
            for (let i = 1; i < lines.length; i++) {
                const cols = lines[i].split(',').map(c => c.trim().replace(/^"|"$/g, ''));
                if (cols.length < 7) continue;

                const [number, typeName, dirText, platformText, originName, destName, depTimeText] = cols;
                const direction = dirText === '上り' ? 'up' : 'down';

                // 種別名からIDを検索（見つからない場合は先頭種別）
                const matchedType = state.trainTypes.find(t => t.name === typeName) || state.trainTypes[0];
                const typeId = matchedType ? matchedType.id : 'local';

                // 駅名からインデックスを検索（見つからない場合は方向に応じた終端駅）
                let originIdx = state.stations.findIndex(s => s.name === originName);
                let destIdx = state.stations.findIndex(s => s.name === destName);
                if (originIdx < 0) originIdx = direction === 'down' ? 0 : state.stations.length - 1;
                if (destIdx < 0) destIdx = direction === 'down' ? state.stations.length - 1 : 0;
                if (originIdx === destIdx) {
                    destIdx = direction === 'down'
                        ? Math.min(state.stations.length - 1, originIdx + 1)
                        : Math.max(0, originIdx - 1);
                }

                const startMinutes = parseTimeToMinutes(depTimeText);
                if (startMinutes === null) continue;

                importedTrains.push({
                    id: `csv_${Date.now()}_${i}_${Math.random().toString(36).slice(2, 5)}`,
                    number: number || `CSV${i}`,
                    direction,
                    typeId,
                    startMinutes,
                    originIdx,
                    destIdx,
                    minPerKm: null,
                    dwellMin: 1,
                    platform: platformText ? platformText.replace(/番線$/, '') : '1'
                });
            }

            if (importedTrains.length === 0) {
                showToast('有効な列車データが見つかりませんでした');
                return;
            }

            if (replaceExisting) {
                state.trains = importedTrains;
            } else {
                state.trains = [...state.trains, ...importedTrains];
            }

            saveToStorage();
            renderTrainList();
            resizeAndDraw();
            closeModal('exportModal');
            showToast(`CSVから${importedTrains.length}本の列車を読み込みました`);
        }

        // ==========================================
        // .oud2 (OuDiaSecond) 形式 入出力
        // ==========================================
        function hexToOud2Color(hex) {
            const clean = String(hex || '#2563eb').replace('#', '');
            if (clean.length !== 6) return '00EB6325';
            const r = clean.slice(0, 2);
            const g = clean.slice(2, 4);
            const b = clean.slice(4, 6);
            return `00${b}${g}${r}`.toUpperCase();
        }

        function oud2ColorToHex(val) {
            const clean = String(val || '').trim();
            if (/^[0-9A-Fa-f]{8}$/.test(clean)) {
                const b = clean.slice(2, 4);
                const g = clean.slice(4, 6);
                const r = clean.slice(6, 8);
                return `#${r}${g}${b}`.toLowerCase();
            }
            return '#2563eb';
        }

        function minutesToOud2Time(totalMin) {
            const clamped = Math.max(0, Math.round(totalMin));
            const h = Math.floor(clamped / 60);
            const m = clamped % 60;
            return `${h}${String(m).padStart(2, '0')}`;
        }

        function parseOud2TimeToMinutes(str) {
            const clean = String(str || '').trim().replace(/:/g, '');
            if (!clean || !/^\d{3,4}$/.test(clean)) return null;
            const padded = clean.padStart(4, '0');
            const h = parseInt(padded.slice(0, 2), 10);
            const m = parseInt(padded.slice(2, 4), 10);
            if (Number.isNaN(h) || Number.isNaN(m) || m > 59) return null;
            return h * 60 + m;
        }

        function downloadOud2File() {
            const lines = [];
            lines.push('FileType=OuDiaSecond.1.06');
            lines.push('Rosen.');
            lines.push(`Rosenmei=${state.routeName || '路線'}`);

            // 駅情報
            state.stations.forEach((st) => {
                lines.push('Eki.');
                lines.push(`Ekimei=${st.name}`);
                lines.push(`Ekijikokukeisiki=${st.isMajor ? 'Jikokukeisiki_Hatsuchaku' : 'Jikokukeisiki_Hatsu'}`);
                lines.push(`Ekikibo=${st.isMajor ? 'Ekikibo_Syuyou' : 'Ekikibo_Ippan'}`);
                lines.push(`Ekikm=${Number(st.km || 0).toFixed(1)}`);
                if (Array.isArray(st.platforms) && st.platforms.length > 0) {
                    lines.push(`EkiBansen=${st.platforms.join(',')}`);
                }
                lines.push('.');
            });

            // 種別情報
            state.trainTypes.forEach((t) => {
                lines.push('Ressyasyubetsu.');
                lines.push(`Syubetsumei=${t.name}`);
                lines.push(`Ryakusyou=${t.name}`);
                lines.push(`JikokuhyouMojiColor=${hexToOud2Color(t.color)}`);
                lines.push(`DiagramSenColor=${hexToOud2Color(t.color)}`);
                lines.push(`DiagramSenStyle=SenStyle_Jissen`);
                lines.push(`MinPerKm=${Number(t.minPerKm || 1.0).toFixed(2)}`);
                lines.push('.');
            });

            // ダイヤ・列車情報
            lines.push('Dia.');
            lines.push('DiaName=標準ダイヤ');

            const downTrains = state.trains.filter(tr => tr.direction === 'down');
            const upTrains = state.trains.filter(tr => tr.direction === 'up');

            const writeDirection = (key, trainsList, isUp) => {
                lines.push(`${key}.`);
                trainsList.forEach((tr) => {
                    const typeIdx = Math.max(0, state.trainTypes.findIndex(t => t.id === tr.typeId));
                    const sched = computeTrainSchedule(tr);
                    const schedByIdx = new Map(sched.map(s => [s.stationIdx, s]));
                    const stationOrder = isUp
                        ? state.stations.map((_, i) => state.stations.length - 1 - i)
                        : state.stations.map((_, i) => i);

                    const jikokuParts = stationOrder.map((stIdx) => {
                        const s = schedByIdx.get(stIdx);
                        if (!s) return '';
                        const code = s.isStop ? '1' : '2';
                        const depStr = minutesToOud2Time(s.depMin);
                        const arrStr = minutesToOud2Time(s.arrMin);
                        const plat = getStationPlatformForTrain(tr, stIdx);
                        const platPart = plat ? `$${plat}` : '';
                        if (s.depMin > s.arrMin && s.isStop) {
                            return `${code};${arrStr}/${depStr}${platPart}`;
                        }
                        return `${code};/${depStr}${platPart}`;
                    });

                    lines.push('Ressya.');
                    lines.push(`Houkou=${isUp ? 'Nobori' : 'Kudari'}`);
                    lines.push(`Syubetsu=${typeIdx}`);
                    lines.push(`Ressyabangou=${tr.number || ''}`);
                    lines.push(`EkiJikoku=${jikokuParts.join(',')}`);
                    lines.push('.');
                });
                lines.push('.');
            };

            writeDirection('Kudari', downTrains, false);
            writeDirection('Nobori', upTrains, true);

            lines.push('.'); // Dia
            lines.push('.'); // Rosen

            const blob = new Blob([lines.join('\r\n')], { type: 'text/plain;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            const safeName = (state.routeName || 'diagram').replace(/[\\/:*?"<>|]/g, '_');
            a.href = url;
            a.download = `${safeName}.oud2`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('.oud2 ファイルを保存しました');
        }

        function handleImportOud2File(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                const text = String(e.target?.result || '');
                importOud2Content(text);
                event.target.value = '';
            };
            reader.onerror = () => {
                showToast('.oud2 ファイルの読み込みに失敗しました');
                event.target.value = '';
            };
            reader.readAsText(file, 'utf-8');
        }

        function importOud2Content(text) {
            const lines = text.replace(/^\uFEFF/, '').split(/\r?\n/);
            const stack = [];
            let routeName = '';
            const stations = [];
            const trainTypes = [];
            const trains = [];
            let currentObj = null;

            for (const rawLine of lines) {
                const line = rawLine.trim();
                if (!line) continue;

                if (line === '.') {
                    const closed = stack.pop();
                    if (closed === 'Eki' && currentObj) {
                        stations.push(normalizeStation(currentObj, stations.length));
                        currentObj = null;
                    } else if (closed === 'Ressyasyubetsu' && currentObj) {
                        trainTypes.push({
                            id: `type_oud_${trainTypes.length + 1}`,
                            name: currentObj.name || `種別${trainTypes.length + 1}`,
                            color: currentObj.color || '#2563eb',
                            minPerKm: currentObj.minPerKm || (trainTypes.length === 0 ? 1.25 : 0.95),
                            stopsAll: true,
                            stopStationIds: []
                        });
                        currentObj = null;
                    } else if (closed === 'Ressya' && currentObj) {
                        trains.push(currentObj);
                        currentObj = null;
                    }
                    continue;
                }

                if (line.endsWith('.') && !line.includes('=')) {
                    const section = line.slice(0, -1);
                    stack.push(section);
                    if (section === 'Eki') {
                        currentObj = { name: '', km: stations.length * 5, isMajor: false, platforms: ['1', '2'] };
                    } else if (section === 'Ressyasyubetsu') {
                        currentObj = { name: '', color: '#2563eb', minPerKm: null };
                    } else if (section === 'Ressya') {
                        const isNobori = stack.includes('Nobori');
                        currentObj = { direction: isNobori ? 'up' : 'down', typeIdx: 0, number: '', ekiJikoku: '' };
                    }
                    continue;
                }

                const eqIdx = line.indexOf('=');
                if (eqIdx === -1) continue;
                const key = line.slice(0, eqIdx).trim();
                const val = line.slice(eqIdx + 1).trim();
                const top = stack[stack.length - 1];

                if (top === 'Rosen' && key === 'Rosenmei') {
                    routeName = val;
                } else if (top === 'Eki' && currentObj) {
                    if (key === 'Ekimei') currentObj.name = val;
                    if (key === 'Ekikm') currentObj.km = parseFloat(val) || 0;
                    if (key === 'Ekikibo' && val.includes('Syuyou')) currentObj.isMajor = true;
                    if (key === 'EkiBansen') {
                        currentObj.platforms = val.split(/[,、\s]+/).map(s => s.trim()).filter(Boolean);
                    }
                } else if (top === 'Ressyasyubetsu' && currentObj) {
                    if (key === 'Syubetsumei') currentObj.name = val;
                    if (key === 'DiagramSenColor' || key === 'JikokuhyouMojiColor') {
                        currentObj.color = oud2ColorToHex(val);
                    }
                    if (key === 'MinPerKm') currentObj.minPerKm = Math.max(0.2, parseFloat(val) || 1.0);
                } else if (top === 'Ressya' && currentObj) {
                    if (key === 'Houkou') currentObj.direction = val === 'Nobori' ? 'up' : 'down';
                    if (key === 'Syubetsu') currentObj.typeIdx = parseInt(val, 10) || 0;
                    if (key === 'Ressyabangou') currentObj.number = val;
                    if (key === 'EkiJikoku') currentObj.ekiJikoku = val;
                }
            }

            if (stations.length >= 2) {
                state.stations = stations.map((st, i) => ({
                    ...st,
                    id: `st_oud_${i + 1}`,
                    km: (typeof st.km === 'number' && !Number.isNaN(st.km)) ? st.km : i * 5
                }));
            }
            if (routeName) {
                state.routeName = routeName;
                const routeEl = document.getElementById('routeTitleDisplay');
                if (routeEl) routeEl.textContent = state.routeName;
            }
            if (trainTypes.length > 0) {
                state.trainTypes = trainTypes;
            }

            const convertedTrains = [];
            trains.forEach((tr, idx) => {
                const isUp = tr.direction === 'up';
                const parts = (tr.ekiJikoku || '').split(',');
                let originIdx = null;
                let destIdx = null;
                let startMinutes = null;
                let basePlatform = '1';
                const stationPlatforms = {};

                parts.forEach((part, pos) => {
                    const clean = part.trim();
                    if (!clean || clean === '0') return;
                    const stIdx = isUp ? (state.stations.length - 1 - pos) : pos;
                    if (stIdx < 0 || stIdx >= state.stations.length) return;

                    const semiIdx = clean.indexOf(';');
                    if (semiIdx === -1) return;
                    const rest = clean.slice(semiIdx + 1);
                    const [timePart, platPart] = rest.split('$');
                    const [arrStr, depStr] = (timePart || '').split('/');
                    const depMin = parseOud2TimeToMinutes(depStr || arrStr);

                    if (platPart && platPart.trim()) {
                        const p = platPart.trim();
                        stationPlatforms[state.stations[stIdx].id] = p;
                        if (originIdx === null) basePlatform = p;
                    }

                    if (originIdx === null && depMin !== null) {
                        originIdx = stIdx;
                        startMinutes = depMin;
                    }
                    if (depMin !== null) {
                        destIdx = stIdx;
                    }
                });

                if (originIdx === null || destIdx === null || originIdx === destIdx || startMinutes === null) return;
                const matchedType = state.trainTypes[tr.typeIdx] || state.trainTypes[0];
                convertedTrains.push({
                    id: `oud_${Date.now()}_${idx}`,
                    number: tr.number || `${600 + idx}M`,
                    direction: tr.direction,
                    typeId: matchedType ? matchedType.id : 'local',
                    startMinutes,
                    originIdx,
                    destIdx,
                    minPerKm: null,
                    dwellMin: 1,
                    platform: basePlatform,
                    stationPlatforms
                });
            });

            if (convertedTrains.length > 0) {
                state.trains = convertedTrains;
            }

            saveToStorage();
            renderTypeFilterButtons();
            renderTrainList();
            resizeAndDraw();
            closeModal('exportModal');
            showToast(`.oud2 を読み込みました（駅:${state.stations.length} / 種別:${state.trainTypes.length} / 列車:${convertedTrains.length}本）`);
        }

        function exportSchedulePdf() {
            const printWin = window.open('', '_blank');
            if (!printWin) {
                showToast('ポップアップがブロックされました。許可してからお試しください');
                return;
            }
            const rowsHtml = state.trains.map(tr => {
                const typeObj = getTypeById(tr.typeId);
                const sched = computeTrainSchedule(tr);
                const first = sched[0];
                const last = sched[sched.length - 1];
                return `
                    <tr>
                        <td>${tr.number}</td>
                        <td><span class="badge" style="background:${typeObj.color}">${typeObj.name}</span></td>
                        <td>${tr.direction === 'down' ? '下り' : '上り'}</td>
                        <td>${tr.platform || '1'}番線</td>
                        <td>${first ? first.stationName : ''}</td>
                        <td>${last ? last.stationName : ''}</td>
                        <td class="mono">${first ? formatMinutesToTime(first.depMin) : ''}</td>
                        <td class="mono">${last ? formatMinutesToTime(last.arrMin) : ''}</td>
                    </tr>
                `;
            }).join('');

            const html = `<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>${state.routeName} 運用表</title>
<style>
    body { font-family: "Noto Sans JP", sans-serif; color: #0f172a; margin: 24px; }
    h1 { font-size: 20px; margin: 0 0 6px; }
    .meta { font-size: 12px; color: #475569; margin-bottom: 16px; }
    table { width: 100%; border-collapse: collapse; font-size: 12px; }
    th, td { border: 1px solid #cbd5e1; padding: 6px 8px; text-align: left; }
    th { background: #0f172a; color: #ffffff; font-weight: bold; }
    tr:nth-child(even) td { background: #f8fafc; }
    .mono { font-family: monospace; font-weight: bold; }
    .badge { display: inline-block; color: #fff; padding: 2px 6px; border-radius: 4px; font-size: 11px; font-weight: bold; }
    @media print { body { margin: 10mm; } }
</style>
</head>
<body>
    <h1>${state.routeName} 運用表</h1>
    <div class="meta">出力日時: ${new Date().toLocaleString('ja-JP')} ／ 全 ${state.trains.length} 本</div>
    <table>
        <thead>
            <tr>
                <th>列車番号</th><th>種別</th><th>方向</th><th>番線</th>
                <th>始発駅</th><th>終着駅</th><th>発車時刻</th><th>到着時刻</th>
            </tr>
        </thead>
        <tbody>${rowsHtml}</tbody>
    </table>
    <script>
        window.onload = function() { window.print(); };
    <\/script>
</body>
</html>`;

            printWin.document.open();
            printWin.document.write(html);
            printWin.document.close();
            showToast('PDF出力（印刷）ウィンドウを開きました');
        }

        function downloadDiagramImage() {
            const canvas = document.getElementById('diagramCanvas');
            if (!canvas) {
                showToast('ダイヤグラムが見つかりません');
                return;
            }
            const url = canvas.toDataURL('image/png');
            const a = document.createElement('a');
            const safeName = (state.routeName || 'diagram').replace(/[\\/:*?"<>|]/g, '_');
            a.href = url;
            a.download = `${safeName}_ダイヤグラム.png`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            showToast('ダイヤグラム画像を保存しました');
        }

        function openAccountModal() {
            document.getElementById('accountNameInput').value = state.account.name;
            document.getElementById('accountIdInput').value = state.account.id;
            renderSavedSlots();
            openModal('accountModal');
        }

        function saveAccountProfile() {
            const name = document.getElementById('accountNameInput').value.trim() || 'ゲスト運転士';
            const id = document.getElementById('accountIdInput').value.trim() || 'guest_01';
            state.account = { name, id };
            document.getElementById('headerAccountLabel').textContent = name;
            saveToStorage();
            showToast('アカウント情報を更新しました');
        }

        function saveCurrentDiagramSlot() {
            const slotName = document.getElementById('saveSlotNameInput').value.trim() || `ダイヤ案_${new Date().toLocaleTimeString('ja-JP', { hour: '2-digit', minute: '2-digit' })}`;
            const snapshot = {
                id: `slot_${Date.now()}`,
                name: slotName,
                accountId: state.account.id,
                savedAt: new Date().toLocaleString('ja-JP'),
                data: {
                    routeName: state.routeName,
                    stations: JSON.parse(JSON.stringify(state.stations)),
                    trainTypes: JSON.parse(JSON.stringify(state.trainTypes)),
                    trains: JSON.parse(JSON.stringify(state.trains))
                }
            };
            state.savedSlots.unshift(snapshot);
            document.getElementById('saveSlotNameInput').value = '';
            saveToStorage();
            renderSavedSlots();
            showToast(`「${slotName}」を保存しました`);
        }

        function renderSavedSlots() {
            const container = document.getElementById('savedSlotsContainer');
            if (!container) return;
            if (state.savedSlots.length === 0) {
                container.innerHTML = '<div class="text-xs text-slate-400 py-3 text-center">保存済みデータはありません</div>';
                return;
            }
            container.innerHTML = '';
            state.savedSlots.forEach(slot => {
                const row = document.createElement('div');
                row.className = 'flex items-center justify-between gap-2 p-2.5 bg-slate-50 border border-slate-200 rounded-xl';
                row.innerHTML = `
                    <div class="min-w-0">
                        <div class="text-xs font-bold text-slate-800 truncate">${slot.name}</div>
                        <div class="text-[10px] text-slate-500">${slot.savedAt} ・ ${slot.data.trains?.length || 0}本</div>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <button type="button" onclick="loadSavedSlot('${slot.id}')" class="px-2.5 py-1 rounded-lg bg-sky-500 hover:bg-sky-400 text-slate-950 font-bold text-xs">読込</button>
                        <button type="button" onclick="deleteSavedSlot('${slot.id}')" class="p-1.5 rounded-lg text-rose-500 hover:bg-rose-50"><i class="fa-solid fa-trash text-xs"></i></button>
                    </div>
                `;
                container.appendChild(row);
            });
        }

        function loadSavedSlot(slotId) {
            const found = state.savedSlots.find(s => s.id === slotId);
            if (!found || !found.data) return;
            state.routeName = found.data.routeName || state.routeName;
            state.stations = found.data.stations || state.stations;
            state.trainTypes = found.data.trainTypes || state.trainTypes;
            state.trains = found.data.trains || [];
            document.getElementById('routeTitleDisplay').textContent = state.routeName;
            saveToStorage();
            renderTypeFilterButtons();
            renderTrainList();
            resizeAndDraw();
            closeModal('accountModal');
            showToast(`「${found.name}」を読み込みました`);
        }

        function deleteSavedSlot(slotId) {
            state.savedSlots = state.savedSlots.filter(s => s.id !== slotId);
            saveToStorage();
            renderSavedSlots();
            showToast('保存データを削除しました');
        }

        // ==========================================
        // 6. キャンバス描画（時間軸＝横軸 / 駅キロ程＝縦軸）
        // ==========================================
        const MARGIN_LEFT = 96;
        const MARGIN_TOP = 44;
        const MARGIN_RIGHT = 32;
        const MARGIN_BOTTOM = 24;

        function updateTimeRange() {
            const s = parseInt(document.getElementById('startHourInput').value, 10);
            const e = parseInt(document.getElementById('endHourInput').value, 10);
            if (!Number.isNaN(s) && !Number.isNaN(e) && e > s) {
                state.startHour = Math.max(0, Math.min(26, s));
                state.endHour = Math.max(state.startHour + 1, Math.min(30, e));
                saveToStorage();
                updateTimeRangeBadge();
                resizeAndDraw();
            }
        }

        function updateTimeRangeBadge() {
            const badge = document.getElementById('timeRangeBadge');
            if (badge) {
                badge.textContent = `${String(state.startHour).padStart(2, '0')}:00 〜 ${String(state.endHour).padStart(2, '0')}:00`;
            }
        }

        function resetViewSettings() {
            state.startHour = 5;
            state.endHour = 27;
            state.zoom = 1.0;
            state.directionFilter = 'all';
            state.typeFilter = 'all';
            document.getElementById('startHourInput').value = '5';
            document.getElementById('endHourInput').value = '27';
            const zoomSlider = document.getElementById('zoomSlider');
            if (zoomSlider) zoomSlider.value = '1.0';
            document.getElementById('zoomLabel').textContent = '100%';
            setDirectionFilter('all');
            renderTypeFilterButtons();
            updateTimeRangeBadge();
            saveToStorage();
            renderTrainList();
            resizeAndDraw();
        }

        function setZoom(val) {
            state.zoom = Math.max(0.6, Math.min(2.4, Number(val) || 1.0));
            const zoomLabel = document.getElementById('zoomLabel');
            if (zoomLabel) zoomLabel.textContent = `${Math.round(state.zoom * 100)}%`;
            const zoomSlider = document.getElementById('zoomSlider');
            if (zoomSlider && parseFloat(zoomSlider.value) !== state.zoom) {
                zoomSlider.value = String(state.zoom);
            }
            saveToStorage();
            resizeAndDraw();
        }

        function changeZoom(delta) {
            setZoom(+(state.zoom + delta).toFixed(2));
        }

        function getKmY(km, maxKm, plotHeight) {
            if (maxKm <= 0) return MARGIN_TOP;
            return MARGIN_TOP + (km / maxKm) * plotHeight;
        }

        function getMinX(minutes, pixelsPerMin) {
            const startMin = state.startHour * 60;
            return MARGIN_LEFT + (minutes - startMin) * pixelsPerMin;
        }

        function resizeAndDraw() {
            const canvas = document.getElementById('diagramCanvas');
            const scrollContainer = document.getElementById('canvasScrollContainer');
            if (!canvas || !scrollContainer) return;

            const totalMinutes = Math.max(60, (state.endHour - state.startHour) * 60);
            const pixelsPerMin = 2.2 * state.zoom;
            const plotWidth = totalMinutes * pixelsPerMin;
            const plotHeight = Math.max(460, state.stations.length * 76 * state.zoom);

            const width = Math.ceil(MARGIN_LEFT + plotWidth + MARGIN_RIGHT);
            const height = Math.ceil(MARGIN_TOP + plotHeight + MARGIN_BOTTOM);

            const dpr = window.devicePixelRatio || 1;
            canvas.width = width * dpr;
            canvas.height = height * dpr;
            canvas.style.width = `${width}px`;
            canvas.style.height = `${height}px`;

            const ctx = canvas.getContext('2d');
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
            ctx.clearRect(0, 0, width, height);

            // 背景
            ctx.fillStyle = '#ffffff';
            ctx.fillRect(0, 0, width, height);

            const maxKm = Math.max(...state.stations.map(s => s.km), 1);

            // 時間グリッド（1時間ごと実線、10分ごと点線）
            for (let m = state.startHour * 60; m <= state.endHour * 60; m += 10) {
                const x = getMinX(m, pixelsPerMin);
                const isHour = m % 60 === 0;
                ctx.beginPath();
                ctx.moveTo(x, MARGIN_TOP);
                ctx.lineTo(x, MARGIN_TOP + plotHeight);
                ctx.strokeStyle = isHour ? '#cbd5e1' : '#f1f5f9';
                ctx.lineWidth = isHour ? 1.2 : 0.8;
                ctx.setLineDash(isHour ? [] : [2, 3]);
                ctx.stroke();
                ctx.setLineDash([]);

                if (isHour) {
                    const hr = Math.floor(m / 60);
                    ctx.fillStyle = '#1e293b';
                    ctx.font = 'bold 12px "Inter", "Noto Sans JP", sans-serif';
                    ctx.textAlign = 'center';
                    ctx.fillText(`${String(hr).padStart(2, '0')}:00`, x, MARGIN_TOP - 14);
                }
            }

            // 駅横線・駅名ラベル
            state.stations.forEach(st => {
                const y = getKmY(st.km, maxKm, plotHeight);
                ctx.beginPath();
                ctx.moveTo(MARGIN_LEFT, y);
                ctx.lineTo(MARGIN_LEFT + plotWidth, y);
                ctx.strokeStyle = st.isMajor ? '#94a3b8' : '#e2e8f0';
                ctx.lineWidth = st.isMajor ? 2 : 1.2;
                ctx.stroke();

                ctx.fillStyle = st.isMajor ? '#0f172a' : '#334155';
                ctx.font = st.isMajor ? 'bold 13px "Noto Sans JP", sans-serif' : 'bold 12px "Noto Sans JP", sans-serif';
                ctx.textAlign = 'right';
                ctx.textBaseline = 'middle';
                const labelSuffix = st.canOvertake ? ' [待]' : '';
                ctx.fillText(`${st.name}${labelSuffix}`, MARGIN_LEFT - 12, y);
            });

            // 列車スジ描画
            const filteredTrains = getFilteredTrains();
            const hitSegments = [];

            filteredTrains.forEach(tr => {
                const typeObj = getTypeById(tr.typeId);
                const schedule = computeTrainSchedule(tr);
                if (schedule.length < 2) return;

                ctx.save();
                ctx.strokeStyle = typeObj.color;
                ctx.lineWidth = tr.direction === 'down' ? 2.2 : 1.8;
                if (tr.direction === 'up') {
                    ctx.setLineDash([5, 2]);
                }

                for (let i = 0; i < schedule.length; i++) {
                    const stop = schedule[i];
                    const y = getKmY(stop.km, maxKm, plotHeight);
                    const xArr = getMinX(stop.arrMin, pixelsPerMin);
                    const xDep = getMinX(stop.depMin, pixelsPerMin);

                    // 停車中の水平線
                    if (stop.depMin > stop.arrMin) {
                        ctx.beginPath();
                        ctx.moveTo(xArr, y);
                        ctx.lineTo(xDep, y);
                        ctx.stroke();
                        hitSegments.push({ x1: xArr, y1: y, x2: xDep, y2: y, train: tr, typeObj, schedule });
                    }

                    // 次の駅への走行斜線
                    if (i < schedule.length - 1) {
                        const nextStop = schedule[i + 1];
                        const nextY = getKmY(nextStop.km, maxKm, plotHeight);
                        const nextXArr = getMinX(nextStop.arrMin, pixelsPerMin);

                        ctx.beginPath();
                        ctx.moveTo(xDep, y);
                        ctx.lineTo(nextXArr, nextY);
                        ctx.stroke();
                        hitSegments.push({ x1: xDep, y1: y, x2: nextXArr, y2: nextY, train: tr, typeObj, schedule });
                    }
                }

                // 列車番号ラベル（始発付近に表示）
                const first = schedule[0];
                const lx = getMinX(first.depMin, pixelsPerMin) + 4;
                const ly = getKmY(first.km, maxKm, plotHeight) + (tr.direction === 'down' ? 12 : -10);
                ctx.setLineDash([]);
                ctx.fillStyle = typeObj.color;
                ctx.font = 'bold 10px "Inter", "Noto Sans JP", sans-serif';
                ctx.textAlign = 'left';
                ctx.fillText(tr.number, lx, ly);

                ctx.restore();
            });

            canvas.__hitSegments = hitSegments;
            canvas.__pixelsPerMin = pixelsPerMin;
        }

        // マウス移動で時刻表示＆ツールチップ
        document.addEventListener('DOMContentLoaded', () => {
            const canvas = document.getElementById('diagramCanvas');
            const tooltip = document.getElementById('diagramTooltip');
            const hoverLabel = document.getElementById('hoverTimeDisplay');

            if (canvas) {
                canvas.addEventListener('mousemove', (e) => {
                    const rect = canvas.getBoundingClientRect();
                    const x = e.clientX - rect.left;
                    const y = e.clientY - rect.top;
                    const ppm = canvas.__pixelsPerMin || 2.2;

                    if (hoverLabel && x >= MARGIN_LEFT) {
                        const mins = state.startHour * 60 + (x - MARGIN_LEFT) / ppm;
                        hoverLabel.textContent = formatMinutesToTime(mins);
                    }

                    const segments = canvas.__hitSegments || [];
                    let matched = null;
                    for (const seg of segments) {
                        const dist = pointToSegmentDistance(x, y, seg.x1, seg.y1, seg.x2, seg.y2);
                        if (dist <= 6) {
                            matched = seg;
                            break;
                        }
                    }

                    if (matched && tooltip) {
                        const first = matched.schedule[0];
                        const last = matched.schedule[matched.schedule.length - 1];
                        const firstPlat = getStationPlatformForTrain(matched.train, first.stationIdx);
                        const lastPlat = getStationPlatformForTrain(matched.train, last.stationIdx);
                        const platText = firstPlat === lastPlat ? `${firstPlat}番線` : `${first.stationName}${firstPlat}番線→${last.stationName}${lastPlat}番線`;
                        tooltip.innerHTML = `
                            <div class="font-bold text-sky-300">${matched.train.number}（${matched.typeObj.name}・${matched.train.direction === 'down' ? '下り' : '上り'}・${platText}）</div>
                            <div class="mt-0.5">${first.stationName} ${formatMinutesToTime(first.depMin)} → ${last.stationName} ${formatMinutesToTime(last.arrMin)}</div>
                        `;
                        tooltip.style.left = `${Math.min(window.innerWidth - 220, e.clientX + 12)}px`;
                        tooltip.style.top = `${Math.min(window.innerHeight - 80, e.clientY + 12)}px`;
                        tooltip.classList.remove('hidden');
                    } else if (tooltip) {
                        tooltip.classList.add('hidden');
                    }
                });

                canvas.addEventListener('mouseleave', () => {
                    if (tooltip) tooltip.classList.add('hidden');
                });
            }

            window.addEventListener('resize', resizeAndDraw);
        });

        function pointToSegmentDistance(px, py, x1, y1, x2, y2) {
            const dx = x2 - x1;
            const dy = y2 - y1;
            const lenSq = dx * dx + dy * dy;
            if (lenSq === 0) return Math.hypot(px - x1, py - y1);
            const t = Math.max(0, Math.min(1, ((px - x1) * dx + (py - y1) * dy) / lenSq));
            return Math.hypot(px - (x1 + t * dx), py - (y1 + t * dy));
        }

        // ==========================================
        // 7. レスポンシブ切替＆AIチャット連携
        // ==========================================
        function toggleMobileSidebar(forceState = null) {
            const sidebar = document.getElementById('leftSidebar');
            const backdrop = document.getElementById('sidebarBackdrop');
            if (!sidebar) return;

            const shouldOpen = typeof forceState === 'boolean'
                ? forceState
                : sidebar.classList.contains('-translate-x-full');

            if (shouldOpen) {
                sidebar.classList.remove('-translate-x-full');
                if (backdrop) backdrop.classList.remove('hidden');
            } else {
                sidebar.classList.add('-translate-x-full');
                if (backdrop) backdrop.classList.add('hidden');
            }
        }

        function setMobileView(view) {
            const sidebar = document.getElementById('leftSidebar');
            const backdrop = document.getElementById('sidebarBackdrop');
            const diagramTab = document.getElementById('mobileTabDiagram');
            const trainsTab = document.getElementById('mobileTabTrains');
            if (!sidebar || !diagramTab || !trainsTab) return;

            if (view === 'trains') {
                sidebar.classList.remove('-translate-x-full');
                sidebar.classList.add('w-full');
                if (backdrop) backdrop.classList.add('hidden');
                trainsTab.className = 'flex-1 py-2 text-center text-sky-400 border-b-2 border-sky-400 transition';
                diagramTab.className = 'flex-1 py-2 text-center text-slate-400 border-b-2 border-transparent transition';
            } else {
                sidebar.classList.add('-translate-x-full');
                sidebar.classList.remove('w-full');
                if (backdrop) backdrop.classList.add('hidden');
                diagramTab.className = 'flex-1 py-2 text-center text-sky-400 border-b-2 border-sky-400 transition';
                trainsTab.className = 'flex-1 py-2 text-center text-slate-400 border-b-2 border-transparent transition';
                resizeAndDraw();
            }
        }

        function toggleAiChat(show) {
            const panel = document.getElementById('aiChatPanel');
            if (!panel) return;
            if (show) {
                panel.classList.remove('hidden');
            } else {
                panel.classList.add('hidden');
            }
        }

        function sendQuickAiPrompt(promptText) {
            const input = document.getElementById('aiChatInput');
            if (!input) return;
            input.value = promptText;
            handleAiChatSubmit(new Event('submit'));
        }

        function appendChatBubble(role, text) {
            const box = document.getElementById('aiChatMessages');
            if (!box) return null;
            const wrap = document.createElement('div');
            if (role === 'user') {
                wrap.className = 'bg-indigo-600 text-white rounded-2xl rounded-tr-sm p-3 text-xs sm:text-sm ml-6 shadow-sm whitespace-pre-wrap';
            } else {
                wrap.className = 'bg-white border border-slate-200 text-slate-800 rounded-2xl rounded-tl-sm p-3 text-xs sm:text-sm mr-4 shadow-sm leading-relaxed whitespace-pre-wrap';
            }
            wrap.textContent = text;
            box.appendChild(wrap);
            box.scrollTop = box.scrollHeight;
            return wrap;
        }

        function buildDiagramContextSummary() {
            const stationSummary = state.stations.map(s => `${s.name}(${s.km}km)`).join(' → ');
            const typeSummary = state.trainTypes.map(t => `${t.name}[${t.minPerKm}分/km]`).join(', ');
            const trainSummary = state.trains.slice(0, 30).map(tr => {
                const t = getTypeById(tr.typeId);
                const sched = computeTrainSchedule(tr);
                const f = sched[0];
                const l = sched[sched.length - 1];
                return `${tr.number}(${t.name},${tr.direction === 'down' ? '下り' : '上り'}): ${f?.stationName || ''} ${f ? formatMinutesToTime(f.depMin) : ''}→${l?.stationName || ''} ${l ? formatMinutesToTime(l.arrMin) : ''}`;
            }).join(' / ');

            return `路線名: ${state.routeName}\n駅一覧: ${stationSummary}\n種別: ${typeSummary}\n列車数: ${state.trains.length}本\n列車抜粋: ${trainSummary}`;
        }

        async function handleAiChatSubmit(e) {
            e.preventDefault();
            const input = document.getElementById('aiChatInput');
            const sendBtn = document.getElementById('aiSendBtn');
            if (!input) return;

            const userMessage = input.value.trim();
            if (!userMessage) return;

            input.value = '';
            appendChatBubble('user', userMessage);
            const thinkingBubble = appendChatBubble('ai', 'ダイヤ状況を分析中...');
            if (sendBtn) sendBtn.disabled = true;

            const systemPrompt = 'あなたは鉄道運行計画とダイヤグラム作成の専門家です。ユーザーの現在のダイヤ情報をもとに、具体的で分かりやすい日本語で改善提案や解説を行ってください。';
            const fullPrompt = `【現在のダイヤ情報】\n${buildDiagramContextSummary()}\n\n【質問・相談】\n${userMessage}`;
            const apiKey = '';
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

            const payload = {
                contents: [{ parts: [{ text: fullPrompt }] }],
                systemInstruction: { parts: [{ text: systemPrompt }] }
            };

            const maxRetries = 3;
            let delayMs = 1000;
            let replyText = '';

            for (let attempt = 0; attempt <= maxRetries; attempt++) {
                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!response.ok) {
                        throw new Error(`HTTP ${response.status}`);
                    }
                    const result = await response.json();
                    const candidateText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                    if (candidateText) {
                        replyText = candidateText.trim();
                        break;
                    }
                    throw new Error('Empty response');
                } catch (err) {
                    if (attempt < maxRetries) {
                        await new Promise(res => setTimeout(res, delayMs));
                        delayMs *= 2;
                    } else {
                        replyText = `現在のダイヤ（${state.routeName}・${state.trains.length}本）を確認しました。\n・優等列車と普通列車の間隔（ヘッドウェイ）を揃えると遅延が波及しにくくなります。\n・途中駅止まり列車を設定すると、主要駅折り返しや混雑区間への集中運転を効率化しやすくなります。`;
                    }
                }
            }

            if (thinkingBubble) {
                thinkingBubble.textContent = replyText;
                const saveBtn = document.createElement('button');
                saveBtn.type = 'button';
                saveBtn.className = 'mt-2 inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 text-[11px] font-bold transition';
                saveBtn.innerHTML = '<i class="fa-solid fa-bookmark"></i>自動生成に記憶する';
                saveBtn.onclick = () => {
                    saveAiMemory(replyText);
                    saveBtn.disabled = true;
                    saveBtn.innerHTML = '<i class="fa-solid fa-check"></i>記憶しました';
                };
                thinkingBubble.appendChild(document.createElement('br'));
                thinkingBubble.appendChild(saveBtn);
            }
            if (sendBtn) sendBtn.disabled = false;
        }

        // ==========================================
        // 8. 初期化実行
        // ==========================================
        function initDiagramBuilder() {
            try {
                loadFromStorage();
                const routeEl = document.getElementById('routeTitleDisplay');
                const startEl = document.getElementById('startHourInput');
                const endEl = document.getElementById('endHourInput');
                const zoomEl = document.getElementById('zoomLabel');
                const accEl = document.getElementById('headerAccountLabel');

                if (routeEl) routeEl.textContent = state.routeName;
                populateHourRangeSelects();
                const zoomSliderEl = document.getElementById('zoomSlider');
                if (zoomSliderEl) zoomSliderEl.value = String(state.zoom);
                if (zoomEl) zoomEl.textContent = `${Math.round(state.zoom * 100)}%`;
                if (accEl) accEl.textContent = state.account.name || 'アカウント';

                updateTimeRangeBadge();
                renderTypeFilterButtons();
                renderTrainList();
                resizeAndDraw();
            } catch (err) {
                console.error('初期化エラー:', err);
            }
        }

        if (document.readyState === 'loading') {
            window.addEventListener('DOMContentLoaded', initDiagramBuilder);
        } else {
            initDiagramBuilder();
        }
    </script>

    <!-- Firebase (Authentication & Cloud Firestore) 連携スクリプト -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, getDoc, deleteDoc, onSnapshot, collection } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        let firebaseDb = null;
        let firebaseAuth = null;
        let currentCloudUser = null;
        let unsubscribeSlots = null;

        function updateCloudStatusUI(statusText, badgeClass, userId = '') {
            const badge = document.getElementById('cloudStatusBadge');
            const uidEl = document.getElementById('cloudUserIdDisplay');
            if (badge) {
                badge.textContent = statusText;
                badge.className = `px-2 py-0.5 rounded-full text-[10px] font-bold ${badgeClass}`;
            }
            if (uidEl) {
                uidEl.textContent = userId || '未認証';
            }
        }

        // 既存データに新しい項目がなくてもエラーにならない安全な正規化関数
        function sanitizeLoadedDiagramData(rawData) {
            const safe = rawData && typeof rawData === 'object' ? rawData : {};
            const safeStations = Array.isArray(safe.stations) && safe.stations.length >= 2
                ? safe.stations.map((st, i) => normalizeStation(st || {}, i))
                : state.stations;
            const safeTypes = Array.isArray(safe.trainTypes) && safe.trainTypes.length > 0
                ? safe.trainTypes.map((t, i) => ({
                    id: t?.id || `type_${i + 1}`,
                    name: t?.name || `種別${i + 1}`,
                    color: t?.color || '#2563eb',
                    minPerKm: typeof t?.minPerKm === 'number' ? t.minPerKm : 1.0,
                    stopsAll: typeof t?.stopsAll === 'boolean' ? t.stopsAll : true,
                    stopStationIds: Array.isArray(t?.stopStationIds) ? t.stopStationIds : []
                }))
                : state.trainTypes;
            const maxIdx = safeStations.length - 1;
            const safeTrains = Array.isArray(safe.trains)
                ? safe.trains.map((tr, i) => ({
                    id: tr?.id || `tr_cloud_${i}`,
                    number: tr?.number || `${600 + i}M`,
                    direction: tr?.direction === 'up' ? 'up' : 'down',
                    typeId: safeTypes.some(t => t.id === tr?.typeId) ? tr.typeId : safeTypes[0].id,
                    startMinutes: typeof tr?.startMinutes === 'number' ? tr.startMinutes : 360,
                    originIdx: Math.max(0, Math.min(maxIdx, Number.isInteger(tr?.originIdx) ? tr.originIdx : 0)),
                    destIdx: Math.max(0, Math.min(maxIdx, Number.isInteger(tr?.destIdx) ? tr.destIdx : maxIdx)),
                    minPerKm: typeof tr?.minPerKm === 'number' ? tr.minPerKm : null,
                    dwellMin: typeof tr?.dwellMin === 'number' ? tr.dwellMin : 1,
                    platform: tr?.platform ? String(tr.platform) : '1',
                    stationPlatforms: tr?.stationPlatforms && typeof tr.stationPlatforms === 'object' ? tr.stationPlatforms : {}
                }))
                : [];
            return {
                routeName: typeof safe.routeName === 'string' && safe.routeName.trim() ? safe.routeName : state.routeName,
                stations: safeStations,
                trainTypes: safeTypes,
                trains: safeTrains,
                aiMemories: Array.isArray(safe.aiMemories) ? safe.aiMemories : []
            };
        }

        // 現在の編集状態をクラウドのオートセーブ領域へ保存
        async function syncCurrentStateToCloud() {
            if (!firebaseDb || !currentCloudUser) return;
            try {
                const autoSaveRef = doc(firebaseDb, 'artifacts', appId, 'users', currentCloudUser.uid, 'diagrams', 'current_workspace');
                await setDoc(autoSaveRef, {
                    routeName: state.routeName,
                    stations: state.stations,
                    trainTypes: state.trainTypes,
                    trains: state.trains,
                    aiMemories: Array.isArray(state.aiMemories) ? state.aiMemories : [],
                    updatedAt: new Date().toISOString()
                }, { merge: true });
            } catch (err) {
                console.warn('クラウド自動保存エラー:', err);
            }
        }

        // 既存の saveToStorage を拡張し、ローカル保存と同時にクラウドへも自動同期
        const originalSaveToStorage = window.saveToStorage;
        window.saveToStorage = function () {
            if (typeof originalSaveToStorage === 'function') originalSaveToStorage();
            syncCurrentStateToCloud();
        };

        // 名前付きダイヤ保存スロットのクラウド対応
        window.saveCurrentDiagramSlot = async function () {
            const input = document.getElementById('saveSlotNameInput');
            const slotName = input?.value.trim() || `ダイヤ案_${new Date().toLocaleTimeString('ja-JP', { hour: '2-digit', minute: '2-digit' })}`;
            const slotId = `slot_${Date.now()}`;
            const snapshot = {
                id: slotId,
                name: slotName,
                accountId: currentCloudUser?.uid || state.account.id,
                savedAt: new Date().toLocaleString('ja-JP'),
                data: {
                    routeName: state.routeName,
                    stations: JSON.parse(JSON.stringify(state.stations)),
                    trainTypes: JSON.parse(JSON.stringify(state.trainTypes)),
                    trains: JSON.parse(JSON.stringify(state.trains)),
                    aiMemories: JSON.parse(JSON.stringify(state.aiMemories || []))
                }
            };

            state.savedSlots.unshift(snapshot);
            if (input) input.value = '';
            if (typeof originalSaveToStorage === 'function') originalSaveToStorage();
            renderSavedSlots();

            if (firebaseDb && currentCloudUser) {
                try {
                    const slotRef = doc(firebaseDb, 'artifacts', appId, 'users', currentCloudUser.uid, 'savedSlots', slotId);
                    await setDoc(slotRef, snapshot);
                    showToast(`「${slotName}」をクラウドに保存しました`);
                    return;
                } catch (err) {
                    console.warn('クラウドスロット保存エラー:', err);
                }
            }
            showToast(`「${slotName}」を保存しました`);
        };

        // スロット読み込み（欠損フィールドを安全に補完）
        window.loadSavedSlot = function (slotId) {
            const found = state.savedSlots.find(s => s.id === slotId);
            if (!found || !found.data) return;
            const safe = sanitizeLoadedDiagramData(found.data);
            state.routeName = safe.routeName;
            state.stations = safe.stations;
            state.trainTypes = safe.trainTypes;
            state.trains = safe.trains;
            state.aiMemories = safe.aiMemories;

            const routeEl = document.getElementById('routeTitleDisplay');
            if (routeEl) routeEl.textContent = state.routeName;
            window.saveToStorage();
            renderTypeFilterButtons();
            renderTrainList();
            resizeAndDraw();
            closeModal('accountModal');
            showToast(`「${found.name}」を読み込みました`);
        };

        // スロット削除（クラウド側も削除）
        window.deleteSavedSlot = async function (slotId) {
            state.savedSlots = state.savedSlots.filter(s => s.id !== slotId);
            if (typeof originalSaveToStorage === 'function') originalSaveToStorage();
            renderSavedSlots();

            if (firebaseDb && currentCloudUser) {
                try {
                    const slotRef = doc(firebaseDb, 'artifacts', appId, 'users', currentCloudUser.uid, 'savedSlots', slotId);
                    await deleteDoc(slotRef);
                } catch (err) {
                    console.warn('クラウドスロット削除エラー:', err);
                }
            }
            showToast('保存データを削除しました');
        };

        async function initFirebaseCloud() {
            try {
                if (typeof __firebase_config === 'undefined') {
                    updateCloudStatusUI('ローカルモード', 'bg-amber-100 text-amber-800', 'ローカル保存中');
                    return;
                }
                const firebaseConfig = JSON.parse(__firebase_config);
                const app = initializeApp(firebaseConfig);
                firebaseDb = getFirestore(app);
                firebaseAuth = getAuth(app);

                // RULE 3: クエリ前に必ず認証を完了させる
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(firebaseAuth, __initial_auth_token);
                } else {
                    await signInAnonymously(firebaseAuth);
                }

                onAuthStateChanged(firebaseAuth, async (user) => {
                    if (!user) return;
                    currentCloudUser = user;
                    updateCloudStatusUI('クラウド同期中', 'bg-emerald-100 text-emerald-800', user.uid);

                    // 1. ワークスペースの復元（新しい項目がなくても安全に補完）
                    try {
                        const autoSaveRef = doc(firebaseDb, 'artifacts', appId, 'users', user.uid, 'diagrams', 'current_workspace');
                        const snap = await getDoc(autoSaveRef);
                        if (snap.exists()) {
                            const safe = sanitizeLoadedDiagramData(snap.data());
                            state.routeName = safe.routeName;
                            state.stations = safe.stations;
                            state.trainTypes = safe.trainTypes;
                            state.trains = safe.trains;
                            state.aiMemories = safe.aiMemories;
                            const routeEl = document.getElementById('routeTitleDisplay');
                            if (routeEl) routeEl.textContent = state.routeName;
                            renderTypeFilterButtons();
                            renderTrainList();
                            resizeAndDraw();
                        }
                    } catch (err) {
                        console.warn('ワークスペース復元エラー:', err);
                    }

                    // 2. 保存済みスロットをリアルタイム購読（RULE 1・RULE 2・エラーコールバック必須）
                    if (unsubscribeSlots) unsubscribeSlots();
                    const slotsCol = collection(firebaseDb, 'artifacts', appId, 'users', user.uid, 'savedSlots');
                    unsubscribeSlots = onSnapshot(
                        slotsCol,
                        (snapshot) => {
                            const cloudSlots = [];
                            snapshot.forEach(d => cloudSlots.push({ id: d.id, ...d.data() }));
                            cloudSlots.sort((a, b) => (b.id > a.id ? 1 : -1));
                            if (cloudSlots.length > 0) {
                                state.savedSlots = cloudSlots;
                                renderSavedSlots();
                            }
                        },
                        (error) => {
                            console.warn('スロット監視エラー:', error);
                        }
                    );
                });
            } catch (err) {
                console.warn('Firebase初期化エラー:', err);
                updateCloudStatusUI('接続エラー', 'bg-rose-100 text-rose-800', 'ローカル保存を使用中');
            }
        }

        initFirebaseCloud();
    </script>
</body>
</html>
