感觉自己有点颓了，于是一个小时写了道大模拟，然后来写篇题解。

题意比较长，就不放出来了，简单来说就是每个人每回合有三张牌，每张牌有不同的效果（改变 $p$ 值、改变出牌方向、让下一个人出两次牌等），每个人需要通过固定的策略控制自己出牌时 $p$ 值不超过 $99$，否则就输。

首先看到这种用字符串表示牌的题，用字符串操作比较麻烦，直接映射成整数。我采用的是加法牌 $+x$ 映射为 $x$，减法牌 $-x$ 映射为 $100+x$，乘法牌 $\times x$ 映射为 $-x$，除法牌 $\div x$ 映射为 $200+x$，固定牌 $=x$ 映射为 $300+x$，三种解牌分别映射为 $1001$、$1002$ 和 $1003$。这样从小到大分别是乘、加、减、除、固定、解牌，方便后面比较。

```cpp
int gid(string s){
    if(s=="A1")return 1;
    if(s=="A2")return 2;
    if(s=="A5")return 5;
    if(s=="A9")return 9;
    //其他牌同理
}
```
把数字映射成对应的字符串同理。

接着考虑存储玩家信息和全局信息。可以用字符串数组存储玩家的名字，二维数组存储玩家的三张牌，再开一个数组存储牌堆。此外设几个变量表示当前玩家、出牌方向、当前是否在 $\texttt{DOUBLE}$ 状态、牌堆顶以及当前的 $p$ 值。

```cpp
string name[1005];
int n,m,k,now_round=1,card[1005][4],heap[300005],top=1;
int now_player=1,next_direction=1,p=0;
bool in_double=0;
```

顺便写个计算下一个玩家的函数。

```cpp
void next_player(){
    now_player+=next_direction;
    if(now_player<=0)now_player+=n;
    if(now_player>n)now_player-=n;
}
```

然后考虑出牌。首先考虑计算出牌后 $p$ 的变化。因为同一类型的牌都被映射成了连续的整数，所以计算变化相对简单。这里有个坑，$p$ 可能是负数，C++ 中整数除法默认是向 $0$ 取整的，需要手动向下取整，或者分讨一下。

```cpp
int gef(int id,int x){
    if(id<0)return x*-id;
    if(id<100)return x+id;
    if(id<200)return x-(id-100);
    if(id<300)return (x>=0?x/(id-200):-((-x+(id-200)-1)/(id-200)));//C++除法默认向0取整，特判一下
    if(id<400)return id-300;
    return x;
}
```

接着是出一张牌的操作，这部分也比较简单，需要注意对解牌的处理。顺便在出牌里面实现进入下一轮，这样主函数就可以直接写 `while(1)turn();` 了。

```cpp
void play(int c){
    int id=card[now_player][c];
    p=gef(id,p);
    if(p>99){
        cout<<name[now_player]<<" lost the game.\n";
        for(int i=1;i<=3;i++)card[now_player][i]=heap[top++];
        if(now_round==m)exit(0);
        cout<<"Round "<<++now_round<<":\n";//新一轮
        p=0;
        next_direction=1;
        in_double=0;
        return;
    }
    card[now_player][c]=heap[top++];
    cout<<name[now_player]<<" used "<<gname(id)<<",now p="<<p<<".\n";//gname是数字转字符串
    if(id==1002)next_direction=-next_direction;
    if(id==1003){
        in_double=1;
        next_player();
        return;
    }
    if(in_double&&id<=1000)in_double=0;//受double影响，且没有出解牌，仍然该玩家出牌
    else next_player();
}
```

紧接着就是最难的部分，也就是回合出牌的实现。首先是出解牌，直接按 $1001$、$1002$、$1003$ 的顺序出即可。

然后最难的部分是出普通牌，需要分在 $\texttt{DOUBLE}$ 状态和不在两种情况，不在 $\texttt{DOUBLE}$ 状态时优先使 $p$ 尽可能大，然后按乘、加、减、除、固定的顺序出，在 $\texttt{DOUBLE}$ 状态时优先使 $p$ 尽可能小，然后按除、减、加、乘、固定的顺序出。前面牌的编号按乘、加、减、除、固定的顺序排的，反过来就是固定、除、减、加、乘，而在 $\texttt{DOUBLE}$ 状态时要求除、减、加、乘、固定的顺序，因此还需要特判一下，让固定的优先级仍然最低。

最后如果无牌可出就随便出一张牌输掉。

```cpp
int altid(int id){//double效果时固定牌优先级最后
    if(id>=300&&id<400)return -100-(id-300);
    return id;
}
#define cd card[now_player]
void turn(){
    if(in_double){
        int use=0;
        for(int i=1;i<=3;i++){//考虑解牌
            if(cd[i]>1000&&(!use||cd[i]<cd[use]))use=i;
        }
        if(use){
            play(use);
            return;
        }
        for(int i=1;i<=3;i++){//考虑普通牌
            if(cd[i]<=1000&&gef(cd[i],p)<=99&&(!use||gef(cd[i],p)<gef(cd[use],p)||(gef(cd[i],p)==gef(cd[use],p)&&altid(cd[i])>altid(cd[use]))))use=i;
        }
        if(use){
            play(use);
            return;
        }
        play(1);//lose
        return;
    }
    int use=0;
    for(int i=1;i<=3;i++){//考虑普通牌
        if(cd[i]<=1000&&gef(cd[i],p)<=99&&(!use||gef(cd[i],p)>gef(cd[use],p)||(gef(cd[i],p)==gef(cd[use],p)&&cd[i]<cd[use])))use=i;
    }
    if(use){
        play(use);
        return;
    }
    for(int i=1;i<=3;i++){//考虑解牌
        if(cd[i]>1000&&(!use||cd[i]<cd[use]))use=i;
    }
    if(use){
        play(use);
        return;
    }
    play(1);//lose
}
```

到这里最难的部分已经过去了，剩下的就只有读入了。

```cpp
void init(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>m>>k;
    for(int i=1;i<=n;i++){
        string s1,s2,s3;
        cin>>name[i]>>s1>>s2>>s3;
        card[i][1]=gid(s1);
        card[i][2]=gid(s2);
        card[i][3]=gid(s3);
    }
    for(int i=1;i<=k;i++){
        string s;
        cin>>s;
        heap[i]=gid(s);
    }
    cout<<"Round 1:\n";
}
int main(){
    init();
    while(1)turn();
}
```

写完之后感觉码量也不算大嘛。

一些细节：
- $p$ 可能小于 $0$，C++ 中整数除法默认向 $0$ 取整，而题目要求向下取整。其实可以用 `p>>1`，因为只有除以 $2$。
- $\texttt{DOUBLE}$ 状态时出过一次牌之后，出第二次牌的时候是没有 $\texttt{DOUBLE}$ 状态的。
- 每一轮时上一轮的失败者先出牌，方向重新变为顺时针，清空上一轮留下的 $\texttt{DOUBLE}$ 状态。
- $\texttt{PASS}$ 是解牌，不能直接当作 $A_0$。

然后是[完整代码](https://www.luogu.com.cn/paste/n8f52ntm)。
