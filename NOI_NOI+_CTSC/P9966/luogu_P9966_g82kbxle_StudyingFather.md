基本思路当然是照题意模拟，不过如何把模拟代码写的优雅一些呢？来一篇基于面向对象思想（OOP）编写的代码的题解。

## 1 基本框架

整个程序事实上分为两个步骤：第一步是机器人初始化，第二步是命令执行。

在第一步，需要为每个机器人设置好它两只手的初始指向目标，并填充命令列表；在第二步，需要不断模拟执行机器人的指令。

## 2 机器人类

机器人类用于存储其自身状态。

```cpp
struct Robot {
  /* id of the robot. */
  int id;
  /* left hand and right hand of the robot. */
  int hand[2];
  /* command list of the robot. */
  vector<Command *> cmd_list;
  /*
   * read command from input and parse it.
   * @return pointer to the parse result.
   */
  Command *parse_command();
  /*
   * initialize the robot.
   * @param id the id of current robot.
   * @param command_num number of commands the robot has.
   */
  void init(int id, int command_num);
} robots[maxn + 5];
```

其中，`parse_command` 函数将输入按题目给出的格式解析成对应的指令存储，`init` 函数用于读入双手位置和命令列表，二者的细节不再赘述。

## 3 计数器类

为了简化代码，为指令计数器设计了一个计数器类。当计数器值归零时，程序将自动退出。

```cpp
struct Counter {
  int cnt;
  /*
   * initialize the counter.
   * @param cnt initial value of the counter.
   */
  void init(int cnt) { this->cnt = cnt; }
  /*
   * make the count decrease by 1.
   * if the count goes zero or negative, terminate the whole program.
   */
  void count() {
    cnt--;
    if (cnt <= 0) exit(0);
  }
} cnter;
```

## 4 指令类

### 4.1 概述

为所有指令定义了一个 `Command` 基类。

```cpp
struct Command {
    /* type of command. */
    CommandType type;
    int refcnt;
    Command() : refcnt(1) {}
    /* pure virtual destructor. */
    virtual ~Command() = 0;
    /*
     * mirror current command.
     * note that implementation need to copy the original command and leave the
     * original command unchanged.
     */
    virtual Command *mirror() = 0;
    /*
     * execute the current command.
     * @param r robot who executes the command.
     * @param is_triggered is the command triggered by other command.
     */
    virtual void exec(Robot &r, bool is_triggered) = 0;
    /* clone current command. */
    virtual Command *clone() = 0;
    virtual CommandType get_trigger_type() {
        return CommandType::empty;
    }
    virtual CommandType get_trigger_command_type() {
        return CommandType::empty;
    }
    /*
     * trigger command, only useful for TriggerCommand class.
     * @param r robot who executes the command.
     */
    virtual void trigger(Robot &r) {}
    /*
     * check if the current command is a trigger command.
     * @return `true` if the current command is a trigger command, otherwise
     * `false`.
     */
    bool is_trigger() {
        return type == CommandType::trigger;
    }
    /*
     * try to trigger other robot after executing the current command.
     * this function is called when a command finishes its execution.
     * @param r robot who executes the command.
     * @param is_triggered is the command triggered by other command.
     */
    void try_trigger(Robot &r, bool is_triggered) {
        int targetid = r.hand[1];

        if (targetid == r.id) {
            // robot can not trigger itself
            return;
        }

        for (auto cmd : robots[targetid].cmd_list) {
            if (!cmd->is_trigger())
                continue;

            if (cmd->get_trigger_type() == CommandType::trigger) {
                if (is_triggered) {
                    cmd->trigger(robots[targetid]);
                    return;
                }
            } else {
                if (type == cmd->get_trigger_type()) {
                    cmd->trigger(robots[targetid]);
                    return;
                }
            }
        }
    }
};
```

接下来，对于每种指令，都定义一个 `Command` 类的子类，子类中定义适当的信息字段，并给出基类函数的实现。

### 4.2 重要成员函数

一部分函数被定义为**纯虚函数**，要求每个类型的指令都给出对应的实现；还有一部分函数被定义为**虚函数**，提供了一个适用于大部分指令的默认实现，并允许一些特殊指令覆盖默认实现。一个例子是 `trigger` 函数，因为只有 `TRIGGER` 类指令是可被**触发**的指令，其他指令则不可被触发，因此提供了一个空函数的默认实现。

所有成员函数中，较为关键的函数的功能描述如下：

- `Command *mirror()`：**复制**并**反转**当前指令。
- `void exec(Robot &r, bool is_triggered)`：**执行**当前指令，参数 `r` 代表执行该指令的机器人，`is_triggered` 代表该指令是否是被其他指令触发执行的。
- `Command *clone()`：**复制**当前指令。
- `void try_trigger(Robot &r, bool is_triggered)`：在当前指令结束后，尝试**触发**其他机器人。该函数实现与指令类型无关。
- `void trigger(Robot &r) {}`：**触发**当前指令。

这些函数的一般实现思路如下：

- `mirror`：先调用 `clone` 函数将当前指令复制。然后在复制后的新指令上执行镜像操作，最后返回新指令的地址，原指令在这一过程中保持不变。需要复制的原因是避免其他无关指令被意外修改（见后文）。
- `exec`：先执行命令，然后更新计数器，在计数器未归零的情况下调用 `try_trigger` 函数尝试触发其他机器人。
- `clone`：调用复制构造函数。
- `trigger`：对于 `TRIGGER` 指令，要干的唯一事情就是执行其包含的指令。对其他类型指令，则全为空函数。

下面以 `SWAP` 指令为例，给出相应的实现。其他大部分类型指令的实现都是类似的，只需按题意来即可，不再赘述。

```cpp
/* swap command class. */
struct SwapCommand : public Command {
  int h, x, y;
  SwapCommand(int h, int x, int y) : h(h), x(x), y(y) {
    type = CommandType::swap;
  }
  ~SwapCommand() {}
  Command *mirror() {
    SwapCommand *new_cmd = this->clone();
    new_cmd->h ^= 1;
    return new_cmd;
  }
  void exec(Robot &r, bool is_triggered);
  SwapCommand *clone() { return (new SwapCommand(*this)); }
};
void SwapCommand::exec(Robot &r, bool is_triggered) {
  swap(robots[r.hand[h]].cmd_list[x], r.cmd_list[y]);
  cout << "Robot " << r.id << " swaps a line of command with Robot "
       << r.hand[h] << "." << '\n';
  cnter.count();
  try_trigger(r, is_triggered);
}
```

### 4.3 特殊实现

部分指令类的实现较为特殊。

#### 4.3.1 REPLACE

`REPLACE` 指令的 `exec` 函数实现如下：

```cpp
void ReplaceCommand::exec(Robot &r, bool is_triggered) {
  robots[r.hand[h]].cmd_list[x] = cmd;
  cout << "Robot " << r.id << " replaces a line of command of Robot "
       << r.hand[h] << "." << '\n';
  cnter.count();
  try_trigger(r, is_triggered);
}
```

这里的代码是一个**浅拷贝**，执行后将存在两个指针指向同一条指令。

在这一前提下，如果 `MIRROR` 指令直接修改一个指针执行的命令内容的话，将可能影响其他无关指令，这事实上是不对的。

事实上，这里用到了**写时复制**（Copy-on-write）的思想。复制时进行浅拷贝，将真正的复制操作推迟到对数据修改时进行，以减少不必要的复制开销。也因此，`mirror` 操作需要先复制，再修改。

那么，能不能一开始就进行深拷贝呢？事实上是做不到的。`REPLACE` 指令的递归深度可以非常深，对这样深的一条链进行深拷贝成本难以接受。事实上，Copy-on-write 对于这样的深层递归也只是在数据修改时复制一层，其余层在后续涉及到修改过程时再进行复制，看起来有那么一点可持久化的意味。

#### 4.3.2 ManualActivateCommand

为了让代码风格更统一，我将人的手动激活操作也抽象为了一个指令类。

为什么手动激活不能直接使用 `ACTIVATE` 的指令类？因为手动激活不算入命令执行计数，同时手动激活执行完毕后也不需要触发其他机器人。除此之外，该类的实现和 `ACTIVATE` 的指令类基本相同。

这样设计后，我们可以认为存在一个虚拟机器人，该机器人装载了 $n$ 条指令，第 $i$ 条指令（从 0 开始计数）触发第 $i$ 个机器人。整个执行过程变成了不断按顺序循环执行该虚拟机器人的指令，直到执行完指定数量的指令为止。

## 5 总结

由于 OOP 思想的运用和一些递归结构的存在，代码整体上保持了一定的可读性。不过，指针的大量运用也带来了内存别名（两个指针指向同一块内容）等问题，稍有不慎就会引入 bug，也是本题的难点所在。

## 完整代码

见 [Submission #1959590 - LibreOJ](https://loj.ac/s/1959590)，代码带有较为详细的注释。
