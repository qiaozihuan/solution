# P17800 [CXOI R7-D] 使一颗心不免哀伤

一开始没看见官方发了题解，那我就只能再试试其他方法，既然官方说本题思路十分丰富，所以我们换个思路，官方做法分别用 partner 对 $\{2k,2k+1\}$（异或 1）凑、用分块拆、用二进制贪心在一条长链上塞数。下面这个做法换个角度：**既然分组这么烦，那就让一条链只放两个点，剩下所有点全丢进另一条链**——分组这一步直接没了。

## 一、无解判定

记 $L=\lfloor\log_2 n\rfloor$、$S=1\oplus2\oplus\cdots\oplus n$（$n\bmod4=0,1,2,3$ 时分别为 $n,1,n+1,0$）。无解只有三条：

1. **$x\ge 2^{L+1}$ 无解。** 任何根到叶路径的异或和都是 $\{1,\dots,n\}$ 某子集的异或和，而编号全 $<2^{L+1}$。
2. **$n=2^k$ 时 $x<n$ 无解。** $1\sim n$ 里只有 $n$ 的第 $k$ 位是 $1$，所以叶子路径的第 $k$ 位就等于「路径上有没有 $n$」。若 $x$ 第 $k$ 位是 $0$，那就没有任何路径含 $n$；可树里每个点的子树中都必有叶子，矛盾。于是 $x$ 第 $k$ 位必须是 $1$，配合第 1 条得 $x\in[n,2n)$。
3. **$n\le3$ 特判。** $n=2$ 只有一条边，异或恒为 $3$。$n=3$ 只有链（异或 $S=0$）和「根带两个儿子」（两条路径 $r\oplus a$、$r\oplus b$ 要相等只能 $a=b$），所以只有 $x=0$。

反过来，$n\ge5$ 且 $n$ 不是 $2$ 的幂时，任何 $x<2^{L+1}$ 都能构造出来。

## 二、主干的异或是被钉死的

只用**恰有两个叶子**的树：根往下一条链（不妨称为脊柱吧），走到某点分叉成两条链 $C_1,C_2$。设脊柱异或为 $A$，两条链异或为 $B_1,B_2$，则

$$\text{路径异或}=A\oplus B_1=A\oplus B_2=x\ \Longrightarrow\ B_1=B_2=B,\quad x=A\oplus B.$$

再把所有点异或起来：

$$S=A\oplus B_1\oplus B_2=A\oplus B\oplus B=\boxed{A}.$$

**脊柱的异或恒等于 $S$，两条挂链的异或恒等于 $B=x\oplus S$。** 这是恒等式，不是选择——前三种做法也都从这里出发，差别只在"怎么把剩余点分成两条异或都是 $B$ 的链"。

## 三、一条链只要两个点

去掉脊柱后剩下的点集 $R$ 总异或为 $S\oplus S=0$，于是

$$C_1\subseteq R\ \text{异或}=B\ \Longrightarrow\ C_2=R\setminus C_1\ \text{异或}=0\oplus B=B.$$

**一条链对了，另一条自动对。** 所以只剩一件事：在 $R$ 里挑一个异或为 $B$ 的子集。而子集可以只有两个点——任取 $a$，令 $b=a\oplus B$，则 $a\oplus b=B$。取

$$C_1=\{a,b\},\qquad C_2=R\setminus\{a,b\}\ \text{（随便什么顺序串成一条链）}.$$

正确性就三行（记 $w=B=x\oplus S$）：

- 走 $C_1$ 的叶子：$S\oplus a\oplus b=S\oplus w=x$；
- 走 $C_2$ 的叶子：$S\oplus\bigoplus_{v\in C_2}v=S\oplus(0\oplus a\oplus b)=S\oplus w=x$；
- 根唯一、每点恰好一个父亲：显然。

也就是说，构造里**没有"分组"这个动作**，只有"找一对"。第三种做法还得在一条链上贪心地塞很多点，这里连那条链都省了，应该还算是好想。

## 四、存在性

**这一块我认为相对重要**，脊柱固定取 $S$ 的**二进制分解**（$S=0$ 取 $\{1,2,3\}$，$S=n+1$ 取 $\{1,n\}$），于是脊柱至多 $L+1$ 个点，$R$ 里至少还有 $n-(L+1)$ 个。

设 $2^h$ 是 $w$ 的最高位，$w=2^h+w'$：

- $2^h=2^L$：对 $a\in[1,2^L)$ 有 $a\oplus w=2^L+(a\oplus w')\in[2^L,2^{L+1})$。越界（$>n$）的 $a$ 恰好 $2^{L+1}-n-1$ 个，再扣掉与脊柱撞车的至多 $2(L+1)$ 个，可用的 $a$ 至少
  $$n-2^L-2(L+1)$$
  个，所以 $n\ge 2^L+2L+3$ 时必然找得到。
- $2^h\le 2^{L-1}$：$a\in[1,2^h)$ 时 $a\oplus w\le 2^{h+1}-1\le 2^L-1\le n$，压根不越界，可用 $a$ 至少 $2^h-2(L+1)$ 个。

会出问题的只有每个 $2$ 的幂块开头的几十个 $n$，外加 $n\le12$。这些**不妨换一条脊柱**（$S$ 只要求"异或和等于 $S$"，元素随便挑）：

| 备选脊柱 | 异或 | 什么时候用 |
|---|---|---|
| $S$ 的二进制分解 | $S$ | 主选 |
| $\{1,2,3\}$ | $0$ | $n\equiv3\pmod4$ |
| $\{1,n\}$ | $n+1$ | $n\equiv2\pmod4$ |
| $\{2,3\}$、$\{4,5\}$ | $1$ | $n\equiv1\pmod4$，$x$ 偏大时主选会挂 |
| $\{2,3,n\}$ | $n\oplus1=n+1$ | $n\equiv2\pmod4$ 且 $x\in\{2,3\}$ |
| $\{1,n-1,n\}$ | $0$ | $n\equiv3\pmod4$ 且 $x$ 接近 $2^L$ |
| $\{4,n-3\}$、$\{1,4,5\}$ | 看 $n$ | 兜底 |
| $n\le12$：枚举所有大小 $\le3$ 的脊柱 | | 小情况 |

程序按顺序试这些脊柱，每条脊柱下的配对搜索就是从 $a=1$ 往上扫、扫到第一个合法就停，所以一组数据 $O(n)$。

## 五、代码
:::success[AC代码，可能相对比较长...]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=100005;
int n,fa[N];
ll x;
bool used[N];
vector<vector<int>> cand;
// 1^2^...^n
ll sxor(int n){
    if(n%4==0)return n;
    if(n%4==1)return 1;
    if(n%4==2)return n+1;
    return 0;
}
// 收集一条"异或和恰好为 want"的候选脊柱
void add(vector<int> v,ll want){
    if(v.empty())return;
    ll s=0;
    for(int u:v){
        if(u<1||u>n)return;
        s^=u;
    }
    if(s!=want)return;
    sort(v.begin(),v.end());
    for(int i=1;i<(int)v.size();i++)if(v[i]==v[i-1])return;
    cand.push_back(v);
}
vector<int> bitsOf(ll s){
    vector<int> v;
    for(int b=0;b<40;b++)if(s>>b&1)v.push_back(1<<b);
    return v;
}
// 主干定了：在剩下的点里找一对 (a,a^w) 作为一条链，其余全塞另一条
bool build(const vector<int>& sp,ll w){
    int k=sp.size();
    if(n-k<3)return 0;    // 两条链都非空
    for(int i=1;i<=n;i++){
        fa[i]=0;
        used[i]=0;
    }
    for(int u:sp)used[u]=1;
    int a=-1,b=-1;
    for(int v=1;v<=n;v++){
        if(used[v])continue;
        ll t=v^w;
        if(t<1||t>n||t==v||used[t])continue;
        a=v,b=t;
        break;
    }
    if(a<0)return 0;
    fa[sp[0]]=0;
    for(int i=1;i<k;i++)fa[sp[i]]=sp[i-1];
    int tail=sp[k-1];
    fa[a]=tail,fa[b]=a;
    int pre=tail;
    for(int v=1;v<=n;v++){
        if(used[v]||v==a||v==b)continue;
        fa[v]=pre;
        pre=v;
    }
    return 1;
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    int T;
    cin>>T;
    while(T--){
        cin>>n>>x;
        if(n==2){
            cout<<(x==3?"Yes\n0 1\n":"No\n");
            continue;
        }
        if(n==3){
            cout<<(x==0?"Yes\n0 1 2\n":"No\n");
            continue;
        }
        int L=0;
        while((1ll<<(L+1))<=n)L++;
        ll S=sxor(n);
        if((n&(n-1))==0){      //n是2的幂
            if(x<n||x>=2ll*n){
                cout<<"No\n";
                continue;
            }
        }else if(x>=(1ll<<(L+1))){
            cout<<"No\n";
            continue;
        }
        if(x==S){
            cout<<"Yes\n0";
            for(int i=2;i<=n;i++)cout<<' '<<i-1;
            cout<<'\n';
            continue;
        }
        ll w=x^S;
        cand.clear();
        add(bitsOf(S),S);//大运来了qwp
        add({1,2,3},S);
        add({1,n},S);
        add({2,3},S);
        add({4,5},S);
        add({1,4,5},S);
        add({4,n-3},S);
        add({2,3,n},S);
        add({1,n-1,n},S);
        add({n-1,n},S);
        if(n<=12){       // 小n直接枚举脊柱
            for(int a=1;a<=n;a++)add({a},S);
            for(int a=1;a<=n;a++)for(int b=a+1;b<=n;b++)add({a,b},S);
            for(int a=1;a<=n;a++)for(int b=a+1;b<=n;b++)for(int c=b+1;c<=n;c++)add({a,b,c},S);
        }
        bool ok=0;
        for(auto&sp:cand){
            if(build(sp,w)){
                ok=1;
                break;
            }
        }
        if(!ok){
            cout<<"No\n";
            continue;
        }
        cout<<"Yes\n";
        for(int i=1;i<=n;i++)cout<<fa[i]<<(i==n?'\n':' ');
    }
    return 0;
}
```

## 关于复杂度问题

每组 $O(n)$：候选脊柱是常数条，每条下面的配对搜索从 $a=1$ 往上扫（一般 $a\le30$ 就停，最坏 $O(n)$），最后把剩余点串成链也是 $O(n)$。空间 $O(n)$。显然足够。
