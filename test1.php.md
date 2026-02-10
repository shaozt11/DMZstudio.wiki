<?php
session_start();

// 意图常量（保留原定义并扩展）
define('QUESTION', 0);
define('COMPLAIN', 1);
define('SHARE', 2);
define('CODE_REQUEST', 3);
define('LANGUAGE_SWITCH', 4);
define('FEEDBACK', 5);
define('TEACHING', 6); // 新增：教学意图（用户正在教机器人）
define('UNKNOWN', 7);

// 编程语言常量
define('LANG_CPP', 'cpp');
define('LANG_PHP', 'php');
define('LANG_PYTHON', 'python');
define('LANG_JAVA', 'java');

class SmartCodeChatbot {
    private $knowledge;       // 基础知识库
    private $codeTemplates;   // 代码模板库（多语言）
    private $context;         // 上下文记忆
    private $coreWords;       // 核心词库
    private $chatHistory;     // 聊天历史
    private $currentLang;     // 当前代码语言
    private $feedbackRecords; // 用户反馈记录
    private $dataFile = 'bot_memory.txt'; // 持久化文件
    private $langNames = [    // 语言名称映射
        LANG_CPP => 'C++',
        LANG_PHP => 'PHP',
        LANG_PYTHON => 'Python',
        LANG_JAVA => 'Java'
    ];
    // 语法高亮规则（简化版）
    private $syntaxHighlighter = [
        LANG_CPP => ['keywords' => ['int', 'void', 'for', 'if', 'return'], 'comment' => '//'],
        LANG_PHP => ['keywords' => ['function', 'echo', 'for', 'if', 'return'], 'comment' => '//'],
        LANG_PYTHON => ['keywords' => ['def', 'for', 'if', 'print', 'return'], 'comment' => '#'],
        LANG_JAVA => ['keywords' => ['public', 'static', 'int', 'for', 'return'], 'comment' => '//']
    ];
    // 新增：存储历史教学格式（用于提示用户）
    private $teachingExamples = [];

    public function __construct() {
        // 初始化学习状态标识（确保Session中存在）
        if (!isset($_SESSION['learning_state'])) {
            $_SESSION['learning_state'] = [
                'status' => false, // false：未学习；true：正在学习
                'type' => '',      // 'code'：学习代码；'normal'：学习知识
                'key' => ''        // 待学习的关键词/模板名
            ];
        }

        if (isset($_SESSION['bot_state'])) {
            $state = $_SESSION['bot_state'];
            // 加载原状态数据
            $this->knowledge = $state['knowledge'] ?? [];
            $this->codeTemplates = $state['codeTemplates'] ?? [];
            $this->context = $state['context'] ?? [];
            $this->coreWords = $state['coreWords'] ?? [];
            $this->chatHistory = $state['chatHistory'] ?? [];
            $this->teachingExamples = $state['teachingExamples'] ?? []; // 加载历史教学示例
            // 加载新增状态数据
            $this->currentLang = $state['currentLang'] ?? LANG_CPP;
            $this->feedbackRecords = $state['feedbackRecords'] ?? [];
        } else {
            // 初始化新状态
            $this->knowledge = [];
            $this->codeTemplates = [];
            $this->context = [];
            $this->coreWords = [];
            $this->chatHistory = [];
            $this->teachingExamples = [];
            $this->currentLang = LANG_CPP;
            $this->feedbackRecords = [];
            $this->loadFromFile(); // 加载持久化数据
            if (empty($this->knowledge)) {
                $this->initDefaultData(); // 初始化默认数据
            }
        }
    }

    // 保存状态到Session（扩展新增字段）
    public function saveState() {
        $_SESSION['bot_state'] = [
            'knowledge' => $this->knowledge,
            'codeTemplates' => $this->codeTemplates,
            'context' => $this->context,
            'coreWords' => $this->coreWords,
            'chatHistory' => $this->chatHistory,
            'teachingExamples' => $this->teachingExamples, // 保存历史教学示例
            'currentLang' => $this->currentLang,
            'feedbackRecords' => $this->feedbackRecords
        ];
    }

    // 初始化默认数据（扩展多语言模板和关键词）
    private function initDefaultData() {
        // 原知识库扩展
        $this->knowledge['编程'] = '编程是和计算机对话的艺术~ 支持切换语言：C++/PHP/Python/Java';
        $this->knowledge['学习'] = '学习就像攒积分，越攒越富有';
        $this->knowledge['语言切换'] = '可以说"切换到Python"来改变代码生成的语言哦';
        $this->knowledge['反馈'] = '有建议可以说"反馈：你的想法"，我会记录下来~';

        // 代码模板扩展为多语言
        $this->codeTemplates['求和函数'] = [
            LANG_CPP => ['int add(int a, int b) {' . "\n    return a + b;\n}", '两数相加的C++函数'],
            LANG_PHP => ['function add($a, $b) {' . "\n    return \$a + \$b;\n}", '两数相加的PHP函数'],
            LANG_PYTHON => ['def add(a, b):' . "\n    return a + b", '两数相加的Python函数'],
            LANG_JAVA => ['public static int add(int a, int b) {' . "\n    return a + b;\n}", '两数相加的Java函数']
        ];
        
        $this->codeTemplates['循环打印'] = [
            LANG_CPP => ['for (int i = 1; i <= 10; i++) {' . "\n    cout << i << endl;\n}", 'C++循环打印1-10'],
            LANG_PHP => ['for ($i = 1; $i <= 10; $i++) {' . "\n    echo \$i . '<br>';\n}", 'PHP循环打印1-10'],
            LANG_PYTHON => ['for i in range(1, 11):' . "\n    print(i)", 'Python循环打印1-10'],
            LANG_JAVA => ['for (int i = 1; i <= 10; i++) {' . "\n    System.out.println(i);\n}", 'Java循环打印1-10']
        ];
        
        // 核心词库扩展
        $this->coreWords = ['编程', '学习', '代码', '函数', '循环', '切换', '语言', '反馈'];
        // 初始化教学示例（用于提示）
        $this->teachingExamples[] = 'Python|def add(a,b): return a+b|两数相加（代码教学示例）';
        $this->teachingExamples[] = '编程是解决问题的过程（知识教学示例）';
        $this->saveToFile(); // 保存默认数据
    }

	    // 从文件加载数据（兼容原文件格式并扩展多语言模板）
	private function loadFromFile() {
	    if (!file_exists($this->dataFile)) return;
	
	    $handle = fopen($this->dataFile, 'r');
	    if (!$handle) return;
	
	    $section = '';
	    while (($line = fgets($handle)) !== false) {
	        $line = trim($line);
	        // 跳过空行（关键修复：避免空行干扰段落识别）
	        if ($line === '') continue;
	
	        // 识别段落开头和结尾
	        if ($line === '===KNOWLEDGE===') $section = 'knowledge';
	        elseif ($line === '===END_KNOWLEDGE===') $section = '';
	        elseif ($line === '===CODE_TEMPLATES===') $section = 'code';
	        elseif ($line === '===END_CODE_TEMPLATES===') $section = '';
	        elseif ($line === '===CORE_WORDS===') $section = 'core';
	        elseif ($line === '===END_CORE_WORDS===') $section = '';
	        elseif ($line === '===FEEDBACK===') $section = 'feedback';
	        elseif ($line === '===END_FEEDBACK===') $section = '';
	        elseif ($line === '===CURRENT_LANG===') $section = 'lang';
	        elseif ($line === '===END_CURRENT_LANG===') $section = '';
	        elseif ($line === '===TEACHING_EXAMPLES===') $section = 'examples';
	        elseif ($line === '===END_TEACHING_EXAMPLES===') $section = '';
	        else {
	            switch ($section) {
	                case 'knowledge':
	                	$val = str_replace('||', '|', $val); // 还原 |
	                    $pos = strpos($line, '|');
	                    if ($pos !== false) {
	                        $key = substr($line, 0, $pos);
	                        $val = substr($line, $pos + 1);
	                        $this->knowledge[$key] = $val;
	                    }
	                    break;
	                case 'code':
	                	$code = str_replace('||', '|', $code);
						$expl = str_replace('||', '|', $expl);
	                    $parts = explode('|', $line, 4);
	                    if (count($parts) === 4) {
	                        list($tplName, $lang, $code, $expl) = $parts;
	                        $this->codeTemplates[$tplName][$lang] = [$code, $expl];
	                    }
	                    break;
	                case 'core':
	                    $this->coreWords[] = $line;
	                    break;
	                case 'feedback':
	                    $this->feedbackRecords[] = $line;
	                    break;
	                case 'lang':
	                    $this->currentLang = $line;
	                    break;
	                case 'examples':
	                    $this->teachingExamples[] = $line;
	                    break;
	            }
	        }
	    }
	    fclose($handle);
	}
	
    // 保存数据到文件（兼容原格式并扩展）
private function saveToFile() {
    $handle = fopen($this->dataFile, 'w');
    if (!$handle) {
        echo "无法保存记忆到文件！";
        return;
    }

    // 保存知识库（替换内容中的 | 为其他符号，避免解析错误）
    fwrite($handle, "===KNOWLEDGE===\n");
    foreach ($this->knowledge as $key => $val) {
        // 关键修复：用特殊符号替换 |，避免内容中的 | 被误解析
        $safeVal = str_replace('|', '||', $val);
        fwrite($handle, $key . '|' . $safeVal . "\n");
    }
    fwrite($handle, "===END_KNOWLEDGE===\n");

    // 保存代码模板（同理处理 |）
    fwrite($handle, "===CODE_TEMPLATES===\n");
    foreach ($this->codeTemplates as $tplName => $langs) {
        foreach ($langs as $lang => $arr) {
            $safeCode = str_replace('|', '||', $arr[0]);
            $safeExpl = str_replace('|', '||', $arr[1]);
            fwrite($handle, $tplName . '|' . $lang . '|' . $safeCode . '|' . $safeExpl . "\n");
        }
    }
    fwrite($handle, "===END_CODE_TEMPLATES===\n");

    // 其他段落保持不变...
    fwrite($handle, "===CORE_WORDS===\n");
    foreach ($this->coreWords as $word) {
        fwrite($handle, $word . "\n");
    }
    fwrite($handle, "===END_CORE_WORDS===\n");

    fwrite($handle, "===FEEDBACK===\n");
    foreach ($this->feedbackRecords as $fb) {
        fwrite($handle, $fb . "\n");
    }
    fwrite($handle, "===END_FEEDBACK===\n");

    fwrite($handle, "===CURRENT_LANG===\n");
    fwrite($handle, $this->currentLang . "\n");
    fwrite($handle, "===END_CURRENT_LANG===\n");

    fwrite($handle, "===TEACHING_EXAMPLES===\n");
    foreach ($this->teachingExamples as $example) {
        fwrite($handle, $example . "\n");
    }
    fwrite($handle, "===END_TEACHING_EXAMPLES===\n");

    fclose($handle);
}


    // 动态学习知识（优化学习逻辑，确保正确存储）
    // 学习方法（核心存储逻辑）
	private function learn($key, $reply, $isCode = false) {
	    error_log("开始学习：key={$key}, isCode={$isCode}");
	
	    if ($isCode) {
	        // 处理代码学习（格式：语言|代码|解释）
	        $parts = explode('|', $reply, 3);
	        if (count($parts) === 3) {
	            list($lang, $code, $expl) = $parts;
	            // 验证语言是否合法
	            if (isset($this->langNames[$lang])) {
	                if (!isset($this->codeTemplates[$key])) {
	                    $this->codeTemplates[$key] = []; // 初始化该模板的语言容器
	                }
	                $this->codeTemplates[$key][$lang] = [$code, $expl]; // 存入代码模板
	                error_log("学习代码模板：{$key}（{$lang}）");
	            } else {
	                error_log("语言不支持：{$lang}");
	            }
	        } else {
	            error_log("代码教学格式错误，应为：语言|代码|解释");
	        }
	    } else {
	        // 处理普通知识学习
	        $this->knowledge[$key] = $reply; // 直接存入知识库
	        error_log("学习知识：{$key}");
	    }
	
	    // 将关键词加入核心词库（确保后续能识别）
	    if (!in_array($key, $this->coreWords)) {
	        $this->coreWords[] = $key;
	    }
	
	    $this->saveToFile(); // 强制写入文件，确保不丢失
	}
	
    // 意图识别（优化教学意图识别）
    private function detectIntent($input) {
        // 若处于学习状态，直接判定为教学意图
        if ($_SESSION['learning_state']['status']) {
            return TEACHING;
        }

        // 反馈意图识别
        if (strpos($input, '反馈：') !== false) {
            return FEEDBACK;
        }

        // 语言切换意图识别
        foreach ($this->langNames as $name) {
            if (strpos($input, "切换到{$name}") !== false) {
                return LANGUAGE_SWITCH;
            }
        }

        // 代码请求意图识别
        if (strpos($input, '写代码') !== false || strpos($input, '编程实现') !== false ||
            (strpos($input, '代码') !== false && (strpos($input, '写') !== false || strpos($input, '生成') !== false))) {
            return CODE_REQUEST;
        }

        // 问题意图识别
        if (strpos($input, '？') !== false || strpos($input, '吗') !== false) {
            return QUESTION;
        }

        // 抱怨意图识别
        if (strpos($input, '难') !== false || strpos($input, '烦') !== false || strpos($input, '累') !== false) {
            return COMPLAIN;
        }

        // 分享意图识别
        if (strpos($input, '今天') !== false || strpos($input, '我') !== false || strpos($input, '分享') !== false) {
            return SHARE;
        }

        return UNKNOWN;
    }
    // 更新上下文（保留原逻辑）
    private function updateContext($input) {
        foreach ($this->coreWords as $word) {
            if (strpos($input, $word) !== false) {
                $this->context[] = $word;
                if (count($this->context) > 3) {
                    array_shift($this->context);
                }
                break;
            }
        }
    }

    // 语法高亮处理
    private function highlightCode($code) {
        $rules = $this->syntaxHighlighter[$this->currentLang];
        // 替换关键词
        foreach ($rules['keywords'] as $kw) {
            $code = preg_replace("/\b{$kw}\b/", "<span style='color: #0066CC; font-weight: bold'>{$kw}</span>", $code);
        }
        // 替换注释
        $code = preg_replace("/{$rules['comment']}.*/", "<span style='color: #008000;'>$0</span>", $code);
        return "<pre style='background: #f5f5f5; padding: 10px; border-radius: 4px;'>{$code}</pre>";
    }

    // 处理语言切换
    private function switchLanguage($input) {
        foreach ($this->langNames as $code => $name) {
            if (strpos($input, $name) !== false) {
                $this->currentLang = $code;
                $this->saveToFile();
                return "已切换到{$name}语言，生成的代码将以{$name}格式呈现~";
            }
        }
        return "未找到该语言，支持的语言有：" . implode('、', $this->langNames);
    }

    // 处理用户反馈
    private function handleFeedback($input) {
        $feedback = trim(str_replace('反馈：', '', $input));
        $time = date('Y-m-d H:i');
        $this->feedbackRecords[] = "[{$time}] {$feedback}";
        $this->saveToFile();
        return "已收到你的反馈：'{$feedback}'，感谢你的建议！";
    }

    // 生成代码回复（优化学习触发逻辑，增加格式提示）
    private function generateCode($input) {
        foreach ($this->codeTemplates as $tplName => $langs) {
            if (strpos($input, $tplName) !== false) {
                // 优先使用当前语言，若无则用C++
                $lang = isset($langs[$this->currentLang]) ? $this->currentLang : LANG_CPP;
                list($code, $expl) = $langs[$lang];
                $highlighted = $this->highlightCode($code);
                return "生成{$this->langNames[$lang]}代码：{$highlighted}\n\n解释：{$expl}\n需要调整的话可以告诉我哦~";
            }
        }

        // 触发代码学习状态，添加历史示例提示
        $exampleHint = '';
        if (!empty($this->teachingExamples)) {
            // 取最近1条代码教学示例
            $lastExample = end($this->teachingExamples);
            if (strpos($lastExample, '代码教学示例') !== false) {
                $exampleHint = "<br>参考之前的格式：{$lastExample}";
            }
        }

        $_SESSION['learning_state'] = [
            'status' => true,
            'type' => 'code',
            'key' => $input
        ];
        return "我还不会生成这个代码，可以教教我吗？<br>请按'语言|代码内容|解释'的格式输入（例如：Python|def add(a,b): return a+b|两数相加）{$exampleHint}：";
    }

    // 处理教学内容（核心修复：明确区分学习状态）
    private function processTeaching($input) {
        $learning = $_SESSION['learning_state'];
        if (!$learning['status']) {
            return "未处于学习状态，请先让我知道你想教我什么~";
        }

        // 根据学习类型处理
        if ($learning['type'] === 'code') {
            $this->learn($learning['key'], $input, true);
        } else {
            $this->learn($learning['key'], $input, false);
        }

        // 重置学习状态
        $_SESSION['learning_state'] = [
            'status' => false,
            'type' => '',
            'key' => ''
        ];
        return "学会啦！以后你问关于「{$learning['key']}」的内容，我就知道怎么回答了~";
    }

    // 主聊天逻辑（优化学习状态流转，知识学习添加示例提示）
    public function chat($input) {
        // 记录用户输入并更新上下文
        $this->chatHistory[] = ['role' => '用户', 'content' => $input];
        $this->updateContext($input);
        $intent = $this->detectIntent($input);
        $response = '';

        // 优先处理教学意图（确保学习状态下的输入被正确处理）
        if ($intent === TEACHING) {
            $response = $this->processTeaching($input);
        } else {
            // 根据其他意图处理
            switch ($intent) {
                case LANGUAGE_SWITCH:
                    $response = $this->switchLanguage($input);
                    break;
                case FEEDBACK:
                    $response = $this->handleFeedback($input);
                    break;
                case CODE_REQUEST:
                    $response = $this->generateCode($input);
                    break;
                case QUESTION:
                    $foundInKnowledge = false;
                    foreach ($this->knowledge as $key => $val) {
                        if (strpos($input, $key) !== false) {
                            $response = $val;
                            $foundInKnowledge = true;
                            break;
                        }
                    }
                    if (!$foundInKnowledge) {
                        // 触发知识学习状态，添加历史示例提示
                        $exampleHint = '';
                        if (!empty($this->teachingExamples)) {
                            // 取最近1条知识教学示例
                            $lastExample = end($this->teachingExamples);
                            if (strpos($lastExample, '知识教学示例') !== false) {
                                $exampleHint = "<br>参考之前的格式：{$lastExample}";
                            }
                        }
                        $_SESSION['learning_state'] = [
                            'status' => true,
                            'type' => 'normal',
                            'key' => $input
                        ];
                        $response = "这个问题我还不知道答案，可以教教我吗？<br>请直接告诉我答案，我会记下来~{$exampleHint}";
                    }
                    break;
                case COMPLAIN:
                    if (!empty($this->context)) {
                        $response = "我懂我懂，" . end($this->context) . "确实不容易，歇会儿再弄~";
                    } else {
                        $response = "别气别气，深呼吸，一切都会顺起来的~";
                    }
                    break;
                case SHARE:
                    $response = "哇，听起来好棒！我也想听听更多细节~";
                    break;
                default:
                    // 触发未知内容学习状态，添加历史示例提示
                    $exampleHint = '';
                    if (!empty($this->teachingExamples)) {
                        $lastExample = end($this->teachingExamples);
                        $exampleHint = "<br>参考之前的格式：{$lastExample}";
                    }
                    $_SESSION['learning_state'] = [
                        'status' => true,
                        'type' => 'normal',
                        'key' => $input
                    ];
                    $response = "我还不太明白「{$input}」的意思，可以教教我吗？<br>请告诉我应该怎么回答~{$exampleHint}";
                    break;
            }
        }

        // 记录机器人回复
        $this->chatHistory[] = ['role' => '机器人', 'content' => $response];
        return $response;
    }

    // 获取聊天历史
    public function getChatHistory() {
        return $this->chatHistory;
    }
    
}


// 实例化机器人并处理请求
$bot = new SmartCodeChatbot();

$userInput = '';
$botReply = '';
if ($_SERVER['REQUEST_METHOD'] === 'POST' && !empty($_POST['input'])) {
    $userInput = trim($_POST['input']);
    if ($userInput === '结束') {
        session_destroy();
        header("Location: " . $_SERVER['PHP_SELF']);
        exit;
    }
    $botReply = $bot->chat($userInput);
}

// 保存状态
$bot->saveState();
?>
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>智能代码聊天助手</title>
    <style>
        .container {
            max-width: 800px;
            margin: 20px auto;
            padding: 20px;
            border: 1px solid #ddd;
            border-radius: 8px;
        }
        .chat-history {
            height: 400px;
            overflow-y: auto;
            margin-bottom: 20px;
            padding: 10px;
            border: 1px solid #eee;
            border-radius: 4px;
        }
        .message {
            margin: 10px 0;
            padding: 8px 12px;
            border-radius: 6px;
            max-width: 70%;
        }
        .user-message {
            background: #e3f2fd;
            margin-left: auto;
        }
        .bot-message {
            background: #f5f5f5;
        }
        .input-area {
            display: flex;
            gap: 10px;
        }
        #user-input {
            flex: 1;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 4px;
        }
        button {
            padding: 10px 20px;
            background: #4CAF50;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
        button:hover {
            background: #45a049;
        }
        pre {
            margin: 5px 0;
            padding: 8px;
            background: #f9f9f9;
            border-radius: 4px;
            overflow-x: auto;
        }
        /* 新增：教学示例提示样式 */
        .example-hint {
            font-size: 0.9em;
            color: #666;
            margin-top: 5px;
            padding: 5px;
            background: #f0f0f0;
            border-radius: 3px;
        }
        /* 新增：高亮关键词样式补充 */
        span {
            white-space: pre-wrap;
        }
    </style>
</head>
<body>
    <div class="container">
        <h2>智能代码聊天助手</h2>
        <div class="chat-history" id="chat-history">
            <?php
            // 展示聊天历史，优化格式显示
            $history = $bot->getChatHistory();
            foreach ($history as $msg) {
                $role = $msg['role'];
                $content = $msg['content'];
                // 替换示例提示为带样式的格式
                $content = str_replace('参考之前的格式：', '<div class="example-hint">参考之前的格式：', $content);
                $content = str_replace('（代码教学示例）', '（代码教学示例）</div>', $content);
                $content = str_replace('（知识教学示例）', '（知识教学示例）</div>', $content);
                
                $class = $role === '用户' ? 'user-message' : 'bot-message';
                echo "<div class='message {$class}'>";
                echo "<strong>{$role}：</strong>";
                // 保留HTML格式（如代码高亮、示例提示）
                echo $content;
                echo "</div>";
            }
            ?>
        </div>
        <form method="POST" class="input-area">
            <input type="text" id="user-input" name="input" placeholder="输入内容...（输入'结束'可清空会话）" required>
            <button type="submit">发送</button>
        </form>
    </div>

    <script>
        // 自动滚动到最新消息
        window.onload = function() {
            scrollToBottom();
        };

        // 表单提交后滚动到底部
        document.querySelector('form').addEventListener('submit', function() {
            setTimeout(scrollToBottom, 100); // 延迟确保DOM已更新
        });

        function scrollToBottom() {
            const chatHistory = document.getElementById('chat-history');
            chatHistory.scrollTop = chatHistory.scrollHeight;
        }

        // 新增：输入框获取焦点
        document.getElementById('user-input').focus();
    </script>
</body>
</html>
