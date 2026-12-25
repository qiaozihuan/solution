人生第一道紫的大模拟，134 行写了 5h。

题目一定要多读几遍。

题目里提到了机器人、指令这两个主体。于是考虑对它们分别建立结构体来增强代码可读性。

```cpp
struct command
{
    string type;
    int h, x, y, z;
    string con;
    int sub;
} cmd[1000005];

struct robot
{
    int hd[2], act[15];
} rbt[105];
```

command 结构体储存了指令的类型、参数，以及 TRIGGER 命令的条件，与指令的子指令的下标。

robot 结构体储存了机器人的左右手指向以及指令下标。

为什么不能直接存储指令呢？

因为 REPLACE 和 TRIGGER 指令包含子指令，若直接存储，它们的大量反复操作会导致不断展开，造成 MLE 和 TLE。

我们写一个 read 函数来进行读入，以方便子指令的递归读入。

```cpp
int read()
{
    int id = cnt++;
    cin >> cmd[id].type;
    if (cmd[id].type == "MOVE")
        cin >> cmd[id].h >> cmd[id].z;
    else if (cmd[id].type == "SWAP")
        cin >> cmd[id].h >> cmd[id].x >> cmd[id].y;
    else if (cmd[id].type == "MIRROR")
        cin >> cmd[id].h >> cmd[id].x;
    else if (cmd[id].type == "REPLACE")
        cin >> cmd[id].h >> cmd[id].x, cmd[id].sub = read();
    else if (cmd[id].type == "ACTIVATE")
        cin >> cmd[id].h;
    else if (cmd[id].type == "TRIGGER")
        cin >> cmd[id].con, cmd[id].con.pop_back(), cmd[id].sub = read();
    return id;
}
```

读入好了，对指令进行运行，再写一个 run 函数。

```cpp
void run(int id, int ord, bool f)
{
    if (k <= 0)
        exit(0);
    if (cmd[ord].type == "SLACKOFF")
    {
        printf("Robot %d slacks off.\n", id);
        k--;
    }
    else if (cmd[ord].type == "MOVE")
    {
        rbt[id].hd[cmd[ord].h] += cmd[ord].z;
        rbt[id].hd[cmd[ord].h] %= n;
        printf("Robot %d moves its %s hand towards Robot %d.\n", id,
               (cmd[ord].h == 0 ? "left" : "right"), rbt[id].hd[cmd[ord].h]);
        k--;
    }
    else if (cmd[ord].type == "SWAP")
    {
        swap(rbt[id].act[cmd[ord].y], rbt[rbt[id].hd[cmd[ord].h]].act[cmd[ord].x]);
        printf("Robot %d swaps a line of command with Robot %d.\n", id, rbt[id].hd[cmd[ord].h]);
        k--;
    }
    else if (cmd[ord].type == "MIRROR")
    {
        rbt[rbt[id].hd[cmd[ord].h]].act[cmd[ord].x] = mirror(rbt[rbt[id].hd[cmd[ord].h]].act[cmd[ord].x]);
        printf("Robot %d modifies a line of command of Robot %d.\n", id, rbt[id].hd[cmd[ord].h]);
        k--;
    }
    else if (cmd[ord].type == "REPLACE")
    {
        cmd[cnt] = cmd[cmd[ord].sub];
        rbt[rbt[id].hd[cmd[ord].h]].act[cmd[ord].x] = cnt++;
        printf("Robot %d replaces a line of command of Robot %d.\n", id, rbt[id].hd[cmd[ord].h]);
        k--;
    }
    else if (cmd[ord].type == "ACTIVATE")
    {
        printf("Robot %d activates Robot %d.\n", id, rbt[id].hd[cmd[ord].h]);
        k--;
        activate(rbt[id].hd[cmd[ord].h]);
    }
    if (rbt[id].hd[1] != id)
        for (int i = 1; i <= m; i++)
            if (cmd[rbt[rbt[id].hd[1]].act[i]].type == "TRIGGER")
                if (cmd[rbt[rbt[id].hd[1]].act[i]].con == cmd[ord].type ||
                    (cmd[rbt[rbt[id].hd[1]].act[i]].con == "TRIGGER" && f))
                {
                    run(rbt[id].hd[1], cmd[rbt[rbt[id].hd[1]].act[i]].sub, true);
                    break;
                }
    return;
}
```

每次非 TRIGGER 的操作，都把全局计数器 k 减一。

id 表示机器人编号，ord 表示指令编号，f 表示是否在 TRIGGER 指令的内部。

注意 REPLACE 指令，要将子指令复制一份，以避免后续 REPLACE 指令的影响。

MIRROR 指令代码较长，专门建立一个函数。

```cpp
int mirror(int ord)
{
    if (cmd[ord].type == "SLACKOFF")
        return ord;
    if (cmd[ord].type == "TRIGGER")
    {
        cmd[cnt] = cmd[ord];
        cmd[cnt + 1] = cmd[cmd[ord].sub];
        cmd[cnt].sub = cnt + 1;
        cmd[cnt + 1].h = (cmd[cnt + 1].h == 0 ? 1 : 0);
        cnt += 2;
        return cnt - 2;
    }
    cmd[cnt] = cmd[ord];
    cmd[cnt].h = (cmd[cnt].h == 0 ? 1 : 0);
    return cnt++;
}
```

仿照 REPLACE 指令，我们修改时也把指令复制一份，以避免后续 REPLACE 指令的影响。特殊地，对于 TRIGGER，子指令也要复制。

ACTIVATE 指令可在主函数中复用，也写一个函数。

```cpp
void activate(int id)
{
    for (int i = 1; i <= m; i++)
        if (cmd[rbt[id].act[i]].type != "TRIGGER")
            run(id, rbt[id].act[i], false);
    return;
}
```

注意判断 TRIGGER 指令。

主程序很简短。

```cpp
int main()
{
    cin >> n >> m >> k;
    for (int i = 0; i < n; i++)
    {
        cin >> rbt[i].hd[0] >> rbt[i].hd[1];
        for (int j = 1; j <= m; j++)
            rbt[i].act[j] = read();
    }
    for (int i = 0; k; i++)
        activate(i % n);
    return 0;
}
```

坑点：
- 不能触发自己的 TRIGGER 指令。
- 在执行前面的指令时后面的指令可能会发生更改，这时需要执行更改后的指令。
- 只有自己最靠前的满足条件的 TRIGGER 指令才会被触发。
- 数组一定要开到足够大。
- 函数间出现了交叉调用，一定要先声明、后实现。
- REPLACE、MIRROR 指令，必须要将指令复制一份。

完整的 AC Code 见 [Submission #508389 - QOJ.ac](https://qoj.ac/submission/508389)。

致敬某位在 2023 年暑假 9.5h 切掉 P8422 的前辈，他的精神必将永垂不朽。

祭奠在某素养营写人机作文写得像人机写的，从而亲手把自己送回初中复读半年的本人。
