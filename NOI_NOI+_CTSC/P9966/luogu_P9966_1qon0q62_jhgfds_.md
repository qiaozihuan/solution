个人认为这题卡常难度远大于代码难度。

# 1.指令

首先写的时候会遇到第一个问题：

这个 `REPLACE` 里面怎么还能套 `REPLACE` 啊，这怎么输入？？？

聪明的你一定想到了，将指令的读入写成一个函数，然后需要的时候递归即可。

为了方便，我们开个结构体来存指令：

```cpp
struct command{
    char cmd,cmdname;
    int h,x,y,z;
    command *c;
    void input();
    void operate(int id,bool tri);//作用后面说
}com[1000000];
int tot=0;
void command::input(){
    read(cmd);
    switch(cmd){
    case 'L':return;
    case 'O':read(h),read(z);return;
    case 'W':read(h),read(x),read(y);return;
    case 'I':read(h),read(x);return;
    case 'E':read(h),read(x);c=&com[++tot];com[tot].input();return;
    case 'C':read(h);return;
    case 'R':read(cmdname);c=&com[++tot];com[tot].input();return;
    }
}
```
解释个事情：

结构体里面不能定义类型是自身的变量，所以不得不定义成指针，`com` 是用来存这个指针指向的指令的。

`cmd` 和 `cmdname` 是 `char` 类型的原因在卡常的部分会说。

# 2.机器人

需要存储一个机器人的状态，即指令和左右手朝向，为方便操作可以记录这个机器人的编号。


```cpp
struct robot{
    int h[2],id;//左右的编号和题目一样，即左为0，右为1。
    command c[20];
    void input(){
        read(h[0]),read(h[1]);
        for(int i=1;i<=m;++i)
        c[i].input();
    }
    void ACTIVATE();
    void TRIGGER(char &cmd1);
    void TRIGGER1(char &cmd1);//作用后面说
}r[101];
```
# 3.基础指令

## 3.1 `SLACKOFF`

按题意输出即可。

## 3.2 `MOVE`

给对应的手加 `z`，再对 `n` 取模即可。

## 3.3 `SWAP`

反正我们 `command` 结构体里面存的东西不多，直接暴力交换即可。

注意这里不要把 `x`，`y` 的含义看反。

## 3.4 `MIRROR`

有个小坑，如果你直接改 `TRIGGER` 的话会出事，因为你改了之后，所有指向它的指令也会被改，所以要先复制再改。

其他的没什么好说的，硬改就好了。

## 3.5 `REPLACE`

把对应指令赋值为它指向的指令即可。

这里有个问题，就是他没有限制 `REPLACE` 中指令的长度，也就是说他可以直接给你五兆的  `REPLACE` 套 `REPLACE`，如果要将一个指令和它指向的指令都进行修改，那么肯定会 TLE，这就是我指令中不存编号的原因。

# 4.高级指令

## 4.1 `ACTIVATE`

依次执行指令即可。

不建议把这个操作直接写到执行指令里面，因为最外面还要对每个机器人依次激活，所以我更建议在机器人的结构体里面写，即之前在「机器人」章中未解释的 `void ACTIVATE();` 函数。

## 4.2 `TRIGGER`

每条指令执行完之后判一下右手指向的机器人能否被这条指令触发 `TRIGGER` 即可。

首先要注意这个指令不能被直接执行，也不能触发其他机器人的 `TRIGGER`。

然后注意题面说了这样一句话：

> 但是，当一个 其他 机器人「执行」完一条「指令」之后

也就是说判断有没有 `TRIGGER` 之前要先判断右手不能指向自己。

还有一个要注意的，`TRIGGER` 触发的指令既能触发 `<COMMANDNAME>` 为 `TRIGGER` 的 `TRIGGER`，又能触发其本身能触发的 `TRIGGER`。

```cpp
inline void robot::TRIGGER(char &cmd){//不由TRIGGER触发的指令触发TRIGGER
    for(int i=1;i<=m;++i){
        if(c[i].cmd=='R'&&c[i].cmdname==cmd){
            c[i].c->operate(id,1);
            return;
        }
    }
}
inline void robot::TRIGGER1(char &cmd1){//由TRIGGER触发的指令触发TRIGGER
    //string cmd2="TRIGGER";
    char cmd2='R';
    for(int i=1;i<=m;++i){
        if(c[i].cmd=='R'&&(c[i].cmdname==cmd1||c[i].cmdname==cmd2)){
            c[i].c->operate(id,1);
            return;
        }
    }
}
inline void robot::ACTIVATE(){//激活
    for(int i=1;i<=m;++i){
        if(k<=0)return;
        c[i].operate(id,0);
    }
}
inline void command::operate(int id,bool tri){//执行指令，参数表示机器人编号和是否由TRIGGER触发
    if(k<=0)return;
    int nid=id;
    auto ncmd=cmd;
    auto nh=h,nx=x,ny=y;//操作完可能会变，所以存下来。
    switch(cmd){
    case 'L':
        k--;
        printf("Robot %d slacks off.\n",id);
        break;
    case 'O':
        k--;
        r[id].h[h]=(r[id].h[h]+z)%n;
        if(h)printf("Robot %d moves its right hand towards Robot %d.\n",id,r[id].h[h]);
        else printf("Robot %d moves its left hand towards Robot %d.\n",id,r[id].h[h]);
        break;
    case 'W':
        k--;
        swap(r[nid].c[ny],r[r[nid].h[nh]].c[nx]);
        printf("Robot %d swaps a line of command with Robot %d.\n",nid,r[nid].h[nh]);
        break;
    case 'I':
        k--;
        if(r[r[id].h[h]].c[x].cmd=='L');
        else if(r[r[id].h[h]].c[x].cmd=='R'){
            if(r[r[id].h[h]].c[x].c->cmd!='L'){
                com[++tot]=*r[r[id].h[h]].c[x].c;
                r[r[id].h[h]].c[x].c=&com[tot];
                r[r[id].h[h]].c[x].c->h^=1;
            }
        }
        else r[r[id].h[h]].c[x].h^=1;
        printf("Robot %d modifies a line of command of Robot %d.\n",id,r[id].h[nh]);
        break;
    case 'E':
        k--;
        r[r[id].h[h]].c[x]=*c;
        // assign_id(r[r[id].h[h]].c[x],r[id].h[h]);
        printf("Robot %d replaces a line of command of Robot %d.\n",id,r[id].h[nh]);
        break;
    case 'C':
        k--;
        printf("Robot %d activates Robot %d.\n",id,r[id].h[nh]);
        r[r[id].h[h]].ACTIVATE();
        break;
    case 'R':return;
    }
    if(r[nid].h[1]!=nid)
    if(!tri)
    r[r[nid].h[1]].TRIGGER(ncmd);
    else 
    r[r[nid].h[1]].TRIGGER1(ncmd);
    return;
}
```


# 5.卡常

## 5.1 比较

字符串比较是很慢的，只比较第二个字符可以减小非常多的时间。

## 5.2 快读

注意我们只需要第二个字符，所以可以把字符串读进来，返回第二个字符。


```cpp
char v[20];int tp;
void read(char &x){
    char c=getchar();
    while(c<'A'||c>'Z')c=getchar();tp=0;
    while(c>='A'&&c<='Z')v[tp++]=c,c=getchar();
    x=v[1];
}
```
## 5.3 `inline`

虽然本地可能看上去没有优化，但是如果就差几毫秒加上是有可能直接卡过的。

# 6.code

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,k;
void read(int &x){
    x=0;
    char c=getchar();
    while(!isdigit(c))c=getchar();
    while(isdigit(c))x=(x<<3)+(x<<1)+(c^48),c=getchar();
}
char v[20];int tp;
void read(char &x){
    char c=getchar();
    while(c<'A'||c>'Z')c=getchar();tp=0;
    while(c>='A'&&c<='Z')v[tp++]=c,c=getchar();
    x=v[1];
}
struct command{
    char cmd,cmdname;
    int h,x,y,z;
    command *c;
    void input();
    void operate(int id,bool tri);
}com[1000000];
int tot=0;
void command::input(){
    read(cmd);
    switch(cmd){
    case 'L':return;
    case 'O':read(h),read(z);return;
    case 'W':read(h),read(x),read(y);return;
    case 'I':read(h),read(x);return;
    case 'E':read(h),read(x);c=&com[++tot];com[tot].input();return;
    case 'C':read(h);return;
    case 'R':read(cmdname);c=&com[++tot];com[tot].input();return;
    }
}
struct robot{
    int h[2],id;
    command c[20];
    void input(){
        read(h[0]),read(h[1]);
        for(int i=1;i<=m;++i)
        c[i].input();
    }
    void ACTIVATE();
    void TRIGGER(char &cmd1);
    void TRIGGER1(char &cmd1);
}r[101];
inline void robot::TRIGGER(char &cmd){
    for(int i=1;i<=m;++i){
        if(c[i].cmd=='R'&&c[i].cmdname==cmd){
            c[i].c->operate(id,1);
            return;
        }
    }
}
inline void robot::TRIGGER1(char &cmd1){
    char cmd2='R';
    for(int i=1;i<=m;++i){
        if(c[i].cmd=='R'&&(c[i].cmdname==cmd1||c[i].cmdname==cmd2)){
            c[i].c->operate(id,1);
            return;
        }
    }
}
inline void robot::ACTIVATE(){
    for(int i=1;i<=m;++i){
        if(k<=0)return;
        c[i].operate(id,0);
    }
}
inline void command::operate(int id,bool tri){
    if(k<=0)return;
    int nid=id;
    auto ncmd=cmd;
    auto nh=h,nx=x,ny=y;
    switch(cmd){
    case 'L':
        k--;
        printf("Robot %d slacks off.\n",id);
        break;
    case 'O':
        k--;
        r[id].h[h]=(r[id].h[h]+z)%n;
        if(h)printf("Robot %d moves its right hand towards Robot %d.\n",id,r[id].h[h]);
        else printf("Robot %d moves its left hand towards Robot %d.\n",id,r[id].h[h]);
        break;
    case 'W':
        k--;
        swap(r[nid].c[ny],r[r[nid].h[nh]].c[nx]);
        printf("Robot %d swaps a line of command with Robot %d.\n",nid,r[nid].h[nh]);
        break;
    case 'I':
        k--;
        if(r[r[id].h[h]].c[x].cmd=='L');
        else if(r[r[id].h[h]].c[x].cmd=='R'){
            if(r[r[id].h[h]].c[x].c->cmd!='L'){
                com[++tot]=*r[r[id].h[h]].c[x].c;
                r[r[id].h[h]].c[x].c=&com[tot];
                r[r[id].h[h]].c[x].c->h^=1;
            }
        }
        else r[r[id].h[h]].c[x].h^=1;
        printf("Robot %d modifies a line of command of Robot %d.\n",id,r[id].h[nh]);
        break;
    case 'E':
        k--;
        r[r[id].h[h]].c[x]=*c;
        printf("Robot %d replaces a line of command of Robot %d.\n",id,r[id].h[nh]);
        break;
    case 'C':
        k--;
        printf("Robot %d activates Robot %d.\n",id,r[id].h[nh]);
        r[r[id].h[h]].ACTIVATE();
        break;
    case 'R':return;
    }
    if(r[nid].h[1]!=nid)
    if(!tri)
    r[r[nid].h[1]].TRIGGER(ncmd);
    else 
    r[r[nid].h[1]].TRIGGER1(ncmd);
    return;
}
inline void slv(){
    read(n),read(m),read(k);
    for(int i=0;i<n;++i){
        r[i].id=i;
        r[i].input();
    }
    int now=0;
    for(;k>0;++now){
        if(now==n)now=0;
        r[now].ACTIVATE();
    }
}
signed main(){
    slv();
    return 0;
}
```
