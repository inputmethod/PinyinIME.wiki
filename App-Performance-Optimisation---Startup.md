App启动优化

概述
背景：第一印象，等待时间与用户留存（等待8s）
启动分类：冷启动 - 从0开始，热启动 - 从后台切换到前台，温启动 - 走lifecycle (官方 App startup time) => 整体流程 -> 优化方向
相关任务：启动前系统行为（启动app, 加载空window，创建进程）干预有限，然后创建Application类，启动UI主线程，创建MainActivity(或者MainService)，最后加载布局，布置屏幕，首帧绘制。（从用户体验角度说，首帧绘制后到绘出屏幕元素这段时间也涵盖到）
优化方向：Application和Activity或Service生命周期

时间测量
方法：adb命令行显示Activity启动时间（如何测Service如输入法）， 手工打点记时。（精确度，线上使用）第一个ui数据展示，addOnDrawListener(API16)或addOnPreDrawListener

启动优化工具
TraceView: 图形化展示执行时间和调用栈，包含所有线程的信息（全面）
Debug.startMethodTracing("filename.trace")
Debug.stopMethodTracing();
sd:/Android/data/xxxpackagename/filename.trace
Android Studio: Device File Explorer (左下角图标弹出选项之一）
Call chart, Frame chart, Top down, Bottom up
线程 - 方法时间：total = self time + children time; Wall clock time > Thread time(CPU执行时间）
工具本身开销（大，x10+, 对个别方法可能成为噪音，带偏优化方向，vs CPU Profiler）

System Trace
结合Android内核数据生成html报告，API18+ -> TraceCompat（向下兼容）
# python systrace.py -t 10 ..... (android studio command line 官方文档)
TraceCompat.beginSession("sessionname");
TraceCompat.endSession();
python ~/Library/Android/sdk/platform-tools/systrace/systrace.py -b 32768 -t 5 -a com.xxx.packagename -o performance.html sched gfx view wm am app
(轻量，cpu利用率直观)
cpu time(优化重点指标) vs wall time, 如锁冲突

侵入式打点, 代码丑，工作量大：System.currentTimeMillis() - 执行时间, SystemClock.currentThreadTimeMillis() - cpu时间
非侵入打点，修改方便：AOP - AspectJ
Joint Point, 程序执行点，方法的调用，方法的执行，获取设置变量，类初始化.
Point Cut, 从Joint Point中指定条件，选出满足条件的点组成Point Cut.
Advice, 插入Hook代码和插入位置（Before, After, Around)
语法：插入位置 + 切入方式（外插call, 内插execute) + 匹配规则 + 插入的代码

异步优化详解
优化技巧：Theme切换（利用用户的错觉）， 子线程分担主线程任务，并行减少时间
异步优化


