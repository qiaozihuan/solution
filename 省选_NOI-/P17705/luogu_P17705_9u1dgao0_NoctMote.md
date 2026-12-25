大模拟 /fn

首先考虑我们需要对于每一个人维护什么，可以用一个结构体来维护一个人的：筹码，底牌，是否弃牌，是否全下。由于一个人已经出局了即筹码归零可以在每一轮开始时直接打上一个出局标签，所以无需维护。

```cpp
struct Player{
    int chip;
    Card dp[2];
    bool vis;//是否弃牌
    bool qx;//是否全下
}a[15];
```


其中的 `Card` 是另一个结构体用来存储牌，只需要维护面值和花色即可：

```cpp
struct Card{int num,col;};
```

然后依次模拟每一轮下注。在开始之前对于每个人手牌和公共牌排序，会让后面的判断更加好写一点。

首先是第一轮下注，考虑依次枚举每一个人，判断是否弃牌（第一轮之前弃牌实际上就是筹码归零了）。然后读入他的底牌，排序后判断是否其是否会下注。

```cpp
for(int i=1;i<=5;i++){
    if(!a[i].vis)continue;//没有筹码了
    a[i].dp[0]=Get();//得到底牌
    a[i].dp[1]=Get();
    sort(a[i].dp,a[i].dp+2,cmp);//排序
    if(!check1(i))a[i].vis=0;//是否会弃牌
    if(onlyone()){over=1;break;}//如果只剩下一个人了直接结束
}
```

其中的排序是按照牌的数值为第一关键字，花色为第二关键字。

```cpp
int rk(int i){return (i==1 ? 14 : i);}//得到面值为i的牌的数值
bool cmp(Card x,Card y){return (x.num==y.num ? x.col<y.col : rk(x.num)<rk(y.num));}//数值第一，花色第二
```

可以提前写一个下注函数，减小码量：


这里面的 `bet` 是一个下注函数

```cpp
void bet(int id,bool flag){//flag为0是普通下注，为1是直接全下
    if(flag)sum+=a[id].chip,a[id].chip=0,a[id].qx=1;
    else sum+=5,a[id].chip-=5;
    return;
}
```

`sum` 是现在所有下注的筹码的和。

其中的 `check1` 根据题意模拟即可。

```cpp
bool check1(int x){
    if(x==1){
        if(a[x].chip<15)return 0;//第一个人，筹码小于15直接弃牌
        if(a[x].dp[0].col!=a[x].dp[1].col)return 0;//如果不是同花色的也直接弃牌
        bet(x,0);//下注
        return 1;
    }else if(x==2){
        if(a[x].chip>=15){bet(x,0);return 1;}//如果有筹码直接下注
        if(rk(a[x].dp[0].num)==14 && rk(a[x].dp[1].num)==14){bet(x,1);return 1;}//双A直接全下
        return 0;//弃牌
    }else if(x==3){
        if(rk(a[x].dp[1].num)==14){bet(x,(a[x].chip<15));return 1;}//有一张A就下注，普通下和全下都可以
        if(abs(a[x].dp[0].num-a[x].dp[1].num)<3){bet(x,(a[x].chip<15));return 1;}//差值低于3也下注，这里不用rk，因为这里不用讨论底牌存在A的情况
        return 0;//弃牌
    }else if(x==4){
        if(rk(a[x].dp[1].num)>11){bet(x,(a[x].chip<15));return 1;}//存在比J大的牌就下注
        return 0;//弃牌
    }
    //注意第5个人是前面恰好有一个人下注就下注，这里有一个恰好
    int cnt=0;
    for(int i=1;i<=4;i++)cnt+=a[i].vis;
    if(cnt!=1)return 0;//不是一个人，弃牌
    bet(x,(a[x].chip<15));//下注
    return 1;
}
```

还有一个 `onlyone` 函数，判断是否只剩下一个人，如果只剩下一个人就把所有下注的筹码给他。

```cpp
bool onlyone(){
    int cnt=0;
    for(int i=1;i<=5;i++)cnt+=a[i].vis;//还剩多少个
    if(cnt==1){
        for(int i=1;i<=5;i++)if(a[i].vis)a[i].chip+=sum;//给钱
        return 1;
    }
    return 0;
}
```

在第一轮结束后需要检查 `over` 标记，如果是 $1$ 需要直接结束当前轮。

然后加入了公共牌，在我的代码里用 `ggp` 来表示，也是要先排序。

考虑进入第二轮下注，主函数中与第一轮不同的是需要多判断一下是否已经全下了，如果全下了也要跳过。

```cpp
for(int i=1;i<=5;i++){
     if(!a[i].vis || a[i].qx)continue;//弃牌或全弃要跳过
     if(!check2(i))a[i].vis=0;
     if(onlyone()){over=1;break;}
}
```

在实现 `check2` 之前我们还需要实现一个函数，用来判断当前 $x$ 能组成的最好的牌型，在 `check2`，`check3` 和最终的比较重会有用到。

```cpp
PII CanForm(int x,int n){//x的底牌和当前的n张公共牌能组成的最大的牌型，返回牌型和关键牌
    map<int,int>cnt;//这是一个桶，非常有用
    cnt[a[x].dp[0].col]++;cnt[a[x].dp[1].col]++;//同花还是比较好判断的将所有花色的出现次数存入桶直接循环查看就好了
    for(int i=1;i<=n;i++)cnt[ggp[i].col]++;
    for(int i=1;i<=4;i++){
        if(cnt[i]>=5){//找到同花了
            int maxn=0;
            if(a[x].dp[0].col==i)maxn=max(maxn,rk(a[x].dp[0].num));//关键牌
            if(a[x].dp[1].col==i)maxn=max(maxn,rk(a[x].dp[1].num));
            for(int j=1;j<=n;j++)if(ggp[j].col==i)maxn=max(maxn,rk(ggp[j].num));
            return {5,maxn};//直接返回，不可能有两个花色同时超过5
        }
    }
    cnt.clear();//清空
    cnt[a[x].dp[0].num]++;cnt[a[x].dp[1].num]++;//出了同花外其他的都跟花色没有关系，直接记面值
    for(int i=1;i<=n;i++)cnt[ggp[i].num]++;
    int maxn=0;
    for(int i=1;i+4<=14;i++){//寻找一个长度为5的顺子
        bool Can=1;
        for(int j=i;j<=i+4;j++){
            int pos=(j==14 ? 1 : j);//A是存在了1中
            if(!cnt[pos]){Can=0;break;}
        }
        if(Can)maxn=i+4;//找到最大的
    }
    if(maxn)return {4,maxn};
    for(int i=1;i<=13;i++)if(cnt[i]>=3)maxn=max(maxn,rk(i));//三条
    if(maxn)return {3,maxn};
    for(int i=1;i<=13;i++)if(cnt[i]>=2)maxn=max(maxn,rk(i));//一对
    if(maxn)return {2,maxn};
    for(int i=1;i<=13;i++)if(cnt[i])maxn=max(maxn,rk(i));//高牌
    return {1,maxn};
}
```

然后就可以实现我们的 `check2` 了，发现第二个人需要我们找一张理想牌，可以不用麻烦的判断，直接枚举就好了，将其当做第四张公共牌。

```cpp
bool check2(int x){
    if(x==1){bet(x,0);return 1;}//第一个人总是下注
    else if(x==2){
        PII res=CanForm(x,3);//现在只有三张公共牌
        if(res.first>=2){bet(x,0);return 1;}//至少有一对
        for(int i=1;i<=13;i++){
            for(int j=1;j<=4;j++){//枚举理想牌
                ggp[4]={i,j};//当第四张公共牌
                res=CanForm(x,4);//注意这里应该传4张公共牌
                if(res.first>=4){bet(x,0);return 1;}//至少有顺子也下注
            }
        }
        return 0;//不下了
    }else if(x==3){
        if(ggp[1].num==ggp[2].num){if(a[x].dp[0].num!=ggp[2].num && a[x].dp[1].num!=ggp[2].num)return 0;}    
        else if(ggp[2].num==ggp[3].num){if(a[x].dp[0].num!=ggp[2].num && a[x].dp[1].num!=ggp[2].num)return 0;}//这里是在考虑如果有两张公共牌相等但是底牌没有这种公共牌就弃牌
        bet(x,0);//否则下注
        return 1;
    }else if(x==4){
        if(rk(a[x].dp[1].num)>rk(ggp[3].num) || rk(a[x].dp[0].num)==rk(ggp[3].num) || rk(a[x].dp[1].num)==rk(ggp[3].num)){bet(x,0);return 1;}//这里下注直接写一起了，如果底牌有数值比数值最大的公共牌高的，或是可以和数值最大的公共牌组成对子就下注
        return 0;//否则弃牌
    }
    bet(x,0);//第五个人总是加注
    return 1;
}
```

然后就是 `check3` 了，没有什么需要注意的地方，还是直接写：

```cpp
bool check3(int x){
    if(x==1){
        PII res=CanForm(x,5);
        if(res.first>=2){bet(x,0);return 1;}//可以组成一对就下注
        return 0;
    }else if(x==2){
        map<int,int>cnt;
        for(int i=1;i<=5;i++)cnt[ggp[i].col]++;
        int maxn=0;
        for(int i=1;i<=4;i++)maxn=max(maxn,cnt[i]);
        if(maxn>=4)return 0;//公共牌有花色出现超过4次就弃牌
        bet(x,0);//下注
        return 1;
    }else if(x==3){bet(x,0);return 1;}//总是下注
    else if(x==4){
        PII res=CanForm(x,5);
        if(res.first>=3){bet(x,0);return 1;}//有三条就下注
        if(res.first==2 && rk(res.second)>rk(ggp[3].num)){bet(x,0);return 1;}//一对数值比公共牌中数值第三大的大也下注，五张公共牌，第三大也就是第三小
        return 0;
    }
    bet(x,0);//第5个人总是下注
    return 1;
}
```

到这里三轮下注都写完了，最后直接找五个人中谁能组成最大的牌型，然后把现在已经下的所有注加给他就好了。

这样子写代码长度应该算比较短了的。

给出完整代码：

::::success[code]
```cpp
#include<bits/stdc++.h>
#define PII pair<int,int>
using namespace std;
struct Card{int num,col;};
struct Player{
    int chip;
    Card dp[2];
    bool vis;//是否弃牌
    bool qx;//是否全下
}a[15];
Card ggp[6];
int sum;//总筹码
int T;
int Deck[20],now;
Card Get(){
    int val=Deck[++now];
    return {(val-1)%13+1,(val-1)/13+1};
}
int rk(int i){return (i==1 ? 14 : i);}
bool cmp(Card x,Card y){return (x.num==y.num ? x.col<y.col : rk(x.num)<rk(y.num));}
void bet(int id,bool flag){
    if(flag)sum+=a[id].chip,a[id].chip=0,a[id].qx=1;
    else sum+=5,a[id].chip-=5;
    return;
}
PII CanForm(int x,int n){
    map<int,int>cnt;
    cnt[a[x].dp[0].col]++;cnt[a[x].dp[1].col]++;
    for(int i=1;i<=n;i++)cnt[ggp[i].col]++;
    for(int i=1;i<=4;i++){
        if(cnt[i]>=5){
            int maxn=0;
            if(a[x].dp[0].col==i)maxn=max(maxn,rk(a[x].dp[0].num));
            if(a[x].dp[1].col==i)maxn=max(maxn,rk(a[x].dp[1].num));
            for(int j=1;j<=n;j++)if(ggp[j].col==i)maxn=max(maxn,rk(ggp[j].num));
            return {5,maxn};
        }
    }
    cnt.clear();
    cnt[a[x].dp[0].num]++;cnt[a[x].dp[1].num]++;
    for(int i=1;i<=n;i++)cnt[ggp[i].num]++;
    int maxn=0;
    for(int i=1;i+4<=14;i++){
        bool Can=1;
        for(int j=i;j<=i+4;j++){
            int pos=(j==14 ? 1 : j);
            if(!cnt[pos]){Can=0;break;}
        }
        if(Can)maxn=i+4;
    }
    if(maxn)return {4,maxn};
    for(int i=1;i<=13;i++)if(cnt[i]>=3)maxn=max(maxn,rk(i));
    if(maxn)return {3,maxn};
    for(int i=1;i<=13;i++)if(cnt[i]>=2)maxn=max(maxn,rk(i));
    if(maxn)return {2,maxn};
    for(int i=1;i<=13;i++)if(cnt[i])maxn=max(maxn,rk(i));
    return {1,maxn};
}
bool check1(int x){
    if(x==1){
        if(a[x].chip<15)return 0;
        if(a[x].dp[0].col!=a[x].dp[1].col)return 0;
        bet(x,0);
        return 1;
    }else if(x==2){
        if(a[x].chip>=15){bet(x,0);return 1;}
        if(rk(a[x].dp[0].num)==14 && rk(a[x].dp[1].num)==14){bet(x,1);return 1;}
        return 0;
    }else if(x==3){
        if(rk(a[x].dp[1].num)==14){bet(x,(a[x].chip<15));return 1;}
        if(abs(a[x].dp[0].num-a[x].dp[1].num)<3){bet(x,(a[x].chip<15));return 1;}
        return 0;
    }else if(x==4){
        if(rk(a[x].dp[1].num)>11){bet(x,(a[x].chip<15));return 1;}
        return 0;
    }
    int cnt=0;
    for(int i=1;i<=4;i++)cnt+=a[i].vis;
    if(cnt!=1)return 0;
    bet(x,(a[x].chip<15));
    return 1;
}
bool check2(int x){
    if(x==1){bet(x,0);return 1;}
    else if(x==2){
        PII res=CanForm(x,3);
        if(res.first>=2){bet(x,0);return 1;}
        for(int i=1;i<=13;i++){
            for(int j=1;j<=4;j++){
                ggp[4]={i,j};
                res=CanForm(x,4);
                if(res.first>=4){bet(x,0);return 1;}
            }
        }
        return 0;
    }else if(x==3){
        if(ggp[1].num==ggp[2].num){if(a[x].dp[0].num!=ggp[2].num && a[x].dp[1].num!=ggp[2].num)return 0;}    
        else if(ggp[2].num==ggp[3].num){if(a[x].dp[0].num!=ggp[2].num && a[x].dp[1].num!=ggp[2].num)return 0;}
        bet(x,0);
        return 1;
    }else if(x==4){
        if(rk(a[x].dp[1].num)>rk(ggp[3].num) || rk(a[x].dp[0].num)==rk(ggp[3].num) || rk(a[x].dp[1].num)==rk(ggp[3].num)){bet(x,0);return 1;}
        return 0;
    }
    bet(x,0);
    return 1;
}
bool check3(int x){
    if(x==1){
        PII res=CanForm(x,5);
        if(res.first>=2){bet(x,0);return 1;}
        return 0;
    }else if(x==2){
        map<int,int>cnt;
        for(int i=1;i<=5;i++)cnt[ggp[i].col]++;
        int maxn=0;
        for(int i=1;i<=4;i++)maxn=max(maxn,cnt[i]);
        if(maxn>=4)return 0;
        bet(x,0);
        return 1;
    }else if(x==3){bet(x,0);return 1;}
    else if(x==4){
        PII res=CanForm(x,5);
        if(res.first>=3){bet(x,0);return 1;}
        if(res.first==2 && rk(res.second)>rk(ggp[3].num)){bet(x,0);return 1;}
        return 0;
    }
    bet(x,0);
    return 1;
}
bool onlyone(){
    int cnt=0;
    for(int i=1;i<=5;i++)cnt+=a[i].vis;
    if(cnt==1){
        for(int i=1;i<=5;i++)if(a[i].vis)a[i].chip+=sum;
        return 1;
    }
    return 0;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>T;
    for(int i=1;i<=15;i++)a[i].chip=100;
    while(T--){
        now=0;
        sum=0;
        bool over=0;
        for(int i=1;i<=15;i++)cin>>Deck[i];
        for(int i=1;i<=5;i++)a[i].vis=(a[i].chip==0 ? 0 : 1),a[i].qx=0;
        for(int i=1;i<=5;i++){
            if(!a[i].vis)continue;
            a[i].dp[0]=Get();
            a[i].dp[1]=Get();
            sort(a[i].dp,a[i].dp+2,cmp);
            if(!check1(i))a[i].vis=0;
            if(onlyone()){over=1;break;}
        }
        if(over)continue;
        ggp[1]=Get();ggp[2]=Get();ggp[3]=Get();
        sort(ggp+1,ggp+4,cmp);
        for(int i=1;i<=5;i++){
            if(!a[i].vis || a[i].qx)continue;
            if(!check2(i))a[i].vis=0;
            if(onlyone()){over=1;break;}
        }
        if(over)continue;
        ggp[4]=Get();ggp[5]=Get();
        sort(ggp+1,ggp+6,cmp);
        for(int i=1;i<=5;i++){
            if(!a[i].vis || a[i].qx)continue;
            if(!check3(i))a[i].vis=0;
            if(onlyone()){over=1;break;}
        }
        if(over)continue;
        PII now={0,0};
        int pos=0;
        for(int i=1;i<=5;i++){
            if(!a[i].vis)continue;
            PII res=CanForm(i,5);
            if(res.first>now.first)now=res,pos=i;
            else if(res.first==now.first && res.second>=now.second)now=res,pos=i;
        }
        a[pos].chip+=sum;
    }
    for(int i=1;i<=5;i++)cout<<a[i].chip<<"\n";
    return 0;
}
```

::::
