# 样本生成脚本优化

## 当前存在的问题
* 正则表达式不够严谨
  pattern = r'(\w+)\s*\([^)]*\)\s*\{'
  - 正则表达式可能误匹配
  - 无法处理宏定义、复杂指针等

* 特征检测的丰富度
  - 简单的字符串匹配
    has_conn_check = 'conn' in code and 'if' in code
  - 问题：
        误报率高（变量名包含"conn"不一定是连接检查）
        无法识别复杂的模式（如嵌套检查、函数指针调用等）

* 准确性判断不足
  当前：基于规则的评分
  if checks_passed >= 3:
      verdict = "correct"
  问题：
  - 规则可能不全面
  - 某些特殊情况无法覆盖

* 引入LLM辅助：
  - 使用小模型辅助判断
  import openai
  def llm_assisted_judgment(code_snippet):
      prompt = f"""
      Analyze this BLE code for protocol compliance:
      {code_snippet}
      
      Check:
      1. Connection validation
      2. Error handling
      3. Buffer overflow risks
      
      Output: correct/incorrect with reasoning
      """
      return openai.ChatCompletion.create(...)


* 样本多样性
  固定模板 + 多样化变体

* 难度分级
  当前：固定难度 "intermediate"

* 跨模块依赖分析
  当前：每个模块独立生成

* 自动质量评估

## 改进方案
* 使用AST（抽象语法树）解析
  - 使用 pycparser 或 clang 解析C代码
    import pycparser    #可以准确提取函数定义、参数、返回类型等

* 引入更深入的分析
  - 数据流分析
  def track_data_flow(code):
  - 追踪变量从定义到使用的路径
  - 检测未初始化的使用、空指针解引用等

  - 控制流分析
  def analyze_control_flow(code):
  - 检测不可达代码、循环复杂度等

* 引入更多错误场景
  1. 注入常见错误模式
  error_patterns = [
      "buffer_overflow",
      "null_pointer_dereference",
      "double_free",
      "use_after_free",
      "missing_error_check",
      "integer_overflow"
  ]

  2. 从真实CVE中学习
  - 从Zephyr GitHub issues中提取历史bug
  - 生成对应的"错误"样本

  3. 代码变异
  def mutate_correct_code(code):
      - 对正确的代码进行变异，引入错误
      - 移除检查、交换参数、修改返回值等
      pass

* 动态难度评估
  def calculate_difficulty(code):
      score = 0 # 代码长度
      score += min(len(code) / 100, 3) # 圈复杂度
      score += cyclomatic_complexity(code) / 5 # 嵌套深度
      score += nesting_depth(code) # API调用次数
      score += count_api_calls(code) * 0.5
      if score < 3:
          return "beginner"
      elif score < 7:
          return "intermediate"
      else:
          return "advanced"

* 考虑模块间调用
  - 分析跨模块调用
  def analyze_cross_module_calls(module_a, module_b):
      检测模块A如何调用模块B
      生成集成测试样本

      sample = {
          "instruction": "Is this cross-module API call correct?",
          "input": f"""
          Module A (host_gatt) calls Module B (host_att):
          {code_snippet}
          """,
          "output": analyze(...)
      }

* 添加自动验证机制
  def validate_sample_quality(sample):
      """检查样本质量"""
      checks = [
          (sample['output'], len(sample['output']) > 200, "输出太短"),
          (sample['verdict_type'], sample['verdict_type'] in ['correct', 'needs_review'], "无效verdict"),
          ('Bluetooth Core Spec' in sample['output'], True, "缺少规范引用"),
          (sample['input'], '```c' in sample['input'], "缺少代码块"),
      ]

      return all(check[1] for check in checks), checks
  for sample in samples:
      valid, issues = validate_sample_quality(sample)
      if not valid:
          logger.warning(f"样本质量问题: {sample.get('file')}")
          for issue in issues:
              logger.warning(f"  - {issue}")
