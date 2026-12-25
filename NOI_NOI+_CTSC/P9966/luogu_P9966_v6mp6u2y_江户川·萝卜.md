场上最后 12min 冲出来的端茶倒水人前来报道。

___


实际上这道题对于其他大模拟（或者 THUPC 往年的模拟）较为简单之处在于：

- 指令仅有 $7$ 种，题面不长，指令不难，题意清晰，容易模拟。往年比如有 [P9381 [THUPC 2023 决赛] 那些脑海里最珍贵的](https://www.luogu.com.cn/problem/P9381) 难点在此。

- 总体流程是线性的，无分支，容易编写代码。往年比如有 [P8422 [THUPC2022 决赛] 德州消消乐](https://www.luogu.com.cn/problem/P8422) 难点在此。

- 并没有涉及诸如计算几何此类细节繁多、难调的算法。往年比如有 [P9141 [THUPC 2023 初赛] 乱西星上的空战](https://www.luogu.com.cn/problem/P9141) 难点在此。

另外，此题场上有约二十个队通过，所以本题定位是小模拟，可做题，可以一试。

~~但是我场上跟指针决一死战差点没冲出来。~~

-----

### Part I 定义

写的时候没有用一些 C++ 语法糖导致实现起来很答辩。

大概就是两个类，指令 和 机器人。

$7$ 种指令需要的参数的并集如下：

- $t$，指定类型。

- $h$，指定哪只手。

- $x,y$，两个整型参数。特别地，在 `TRIGGER` 中 $x$ 指定了触发的指令类型。

- $w$，子指令。代码中使用指针实现。

指令分别的参数请见代码。

然后实现一下指令的输入输出，扔一个触发指令的空函数，这块就搞定了。

机器人类中的参数基本就是两只手指向的机器人编号和自身的若干指令。

### Part II 触发指令

其实核心就在这块了。

由于我采用的是先触发指令再输出的形式，所以需要预先存一下这个指令是什么，否则会被 `SWAP` 等操作覆盖。

然后实际上七种指令都挺好维护的。

最后触发完记得看看右手有没有 `TRIGGER`。不能自己 `TRIGGER` 自己。

### Part III 这就完了吗？

~~你以为我为什么会和指针决一死战。~~

考虑我们的指针是会被复制的。比如说 `REPLACE` 函数。

一旦指针内部的参数被改，被复制的地方也会被牵连。

但是考虑到数据可能会存在 `REPLACE` 和 `TRIGGER` 嵌套的指令，不用指令去做可能并不是很容易。

可以考虑开个内存池！具体地，当你每次复制一个指针时，不去复制指针，而是将指针内部参数存在一个地方，新指针指向那个地方即可。

改完就喜提 TLE。想想为什么。

存在一种极端情况，就是场上只有一个非 `TRIGGER` 指令。这样最劣复杂度是 $O(nmk)$ 的。常数小没准能过，但是显然可以优化。

比如说给每个机器人打一个 `tag`，标记这个机器人的所有指令是否都是 `TRIGGER`。暴力维护这个 `tag` 复杂度都是对的，大概是 $O(nk)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,k;
struct op{
    // 1 SLACKOFF
    // 2 MOVE h x
    // 3 SWAP h x y
    // 4 MIRROR h x
    // 5 REPLACE h x w
    // 6 ACTIVATE h
    // 7 TRIGGER x w
    int typ;
    bool h;int x,y;
    op* w;
    op(int _t=0,int _h=0,int _x=0,int _y=0,op* _w=NULL):typ(_t),h(_h),x(_x),y(_y),w(_w){}
    inline void inp(){
        string s,t;cin>>s;char q[8]="LOWIECR";
        switch(s[1]){
            case 'L':h=0;typ=1;break;
            case 'O':typ=2;cin>>h>>x;break;
            case 'W':typ=3;cin>>h>>x>>y;break;
            case 'I':typ=4;cin>>h>>x;break;
            case 'E':typ=5;cin>>h>>x;w=new op;w->inp();break;
            case 'C':typ=6;cin>>h;break;
            case 'R':typ=7;
                h=0;
                cin>>t;
                for(int i=0;i<7;i++) if(t[1]==q[i]){x=i+1;break;}
                w=new op;
                w->inp();break;
        }
        // cout<<typ<<' '<<h<<' '<<x<<' '<<y<<'\n';
    }
    inline void mov(int id,bool R);
    inline void outp(int id);
}pl[2000005];int tot;
int Cnt=0;
struct pla{
    int hd[2];bool f;
    op p[11];
    inline void inp(){
        cin>>hd[0]>>hd[1];
        f=1;
        for(int i=1;i<=m;i++) p[i].inp(),f&=(p[i].typ==7);
    }
}P[105];
inline void acti(int x){
    if(P[x].f) return;
    for(int i=1;i<=m;i++) P[x].p[i].mov(x,0);
}
inline void chk(int x){
    P[x].f=1;
    for(int i=1;i<=m;i++) P[x].f&=(P[x].p[i].typ==7);
}
inline void op::mov(int id,bool R){
    // auto &qqq=P[43].p[7];
    // cout<<id<<'\n';
    // if(qqq.w!=NULL)cout<<qqq.w->typ<<' '<<qqq.w->h<<' '<<qqq.w->x<<' '<<qqq.w->y<<' '<<P[43].hd[0]<<' '<<P[43].hd[1]<<'\n';
    if(typ==7) return;
    op tmp=*this;
    // cout<<tmp.h<<'\n';
    int to=P[id].hd[tmp.h];
    if(tmp.typ==1);
    else if(tmp.typ==2) P[id].hd[tmp.h]=(to+tmp.x)%n;
    else if(tmp.typ==3){swap(P[id].p[tmp.y],P[to].p[tmp.x]);chk(id);chk(to);}
    else if(tmp.typ==4){
        // if(qqq.w!=NULL)cout<<qqq.w->typ<<' '<<qqq.w->h<<' '<<qqq.w->x<<' '<<qqq.w->y<<' '<<P[43].hd[0]<<' '<<P[43].hd[1]<<'\n';
        // cout<<to<<' '<<x<<' '<<P[to].p[x].typ<<'\n';
        if(P[to].p[tmp.x].typ==7){
            pl[++tot]=*P[to].p[tmp.x].w;
            pl[tot].h^=1;
            P[to].p[tmp.x].w=&pl[tot];
        }
        else P[to].p[tmp.x].h^=1;
        // if(qqq.w!=NULL)cout<<qqq.w->typ<<' '<<qqq.w->h<<' '<<qqq.w->x<<' '<<qqq.w->y<<' '<<P[43].hd[0]<<' '<<P[43].hd[1]<<'\n';
    }
    else if(tmp.typ==5){
        P[to].p[tmp.x].typ=tmp.w->typ;
        P[to].p[tmp.x].h=tmp.w->h;
        P[to].p[tmp.x].x=tmp.w->x;
        P[to].p[tmp.x].y=tmp.w->y;
        if(tmp.w->w!=NULL){
            pl[++tot]=*tmp.w->w;
            P[to].p[tmp.x].w=&pl[tot];
        }
        else P[to].p[tmp.x].w=NULL;
        chk(to);
    }
    tmp.outp(id);
    if(tmp.typ==6) acti(to);
    to=P[id].hd[1];
    if(to==id) return; 
    for(int i=1;i<=m;i++){
        // if(i==8) cout<<P[to].p[i].typ<<" "<<P[to].p[i].x<<" "<<P[to].p[i].y<<'\n';
        if(P[to].p[i].typ==7){
            if(P[to].p[i].x==7){ 
                if(R){P[to].p[i].w->mov(to,1);break;}                
            }
            else if(tmp.typ==P[to].p[i].x){P[to].p[i].w->mov(to,1);break;}
        }
    }
}
inline void op::outp(int id){
    switch(typ){
        case 1:printf("Robot %d slacks off.\n",id);break;
        case 2:printf("Robot %d moves its %s hand towards Robot %d.\n",id,h?"right":"left",P[id].hd[h]);break;
        case 3:printf("Robot %d swaps a line of command with Robot %d.\n",id,P[id].hd[h]);break;
        case 4:printf("Robot %d modifies a line of command of Robot %d.\n",id,P[id].hd[h]);break;
        case 5:printf("Robot %d replaces a line of command of Robot %d.\n",id,P[id].hd[h]);break;
        case 6:printf("Robot %d activates Robot %d.\n",id,P[id].hd[h]);break;
    }
    Cnt++;
    if(Cnt>=k) exit(0);
}
int main(){
    // string name="A";freopen((name+".in").c_str(),"r",stdin);freopen((name+".out").c_str(),"w",stdout);
    std::ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>m>>k;
    for(int i=0;i<n;i++) P[i].inp();
    while(1){
        for(int i=0;i<n;i++) acti(i);
    }
    return 0;
}
```
