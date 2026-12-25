## 前言

绝妙的题啊，但是这是不是紫。

UPD：题变成紫了，修正了一处错误。

## 题目分析

首先这个运算不具有结合律，用一个不对称的三元串就可以证。容易发现变换后的串每一位都是原串中的一个区间组成的。

::::error[之前有一部分，我在狗叫，里面内容不完全正确，仅保留做参考，不建议阅读。错误的原因详见里面的折叠筐。]

于是其实已经有一个及其暴力的做法了：设 $f_{i,j}$ 表示新串长度为 $i$，原来串此时匹配到 $j$ 的情况数。转移可以从 $f_{i-1,k}$ 来转移，这需要处理出来 $[k+1,j]$ 是否可以变成 $0/1$，不妨令 $g_{l,r}$ 表示 $[l,r]$ 能变成的不同的数的种类。



可以尝试预处理出来 $g$ 在暴力 DP $f$，时间复杂度 $O(n^3)$。

考虑特殊性质发现都满足 $len>3$ 时 $g$ 值是 $2$，据此猜测任何一个长度超过 $3$ 的串都可以变成 $0/1$ 中任意一个。考虑怎么证明：你尝试把每个 $1$ 都变成 $0$ 就成全 $0$ 串了，手动分讨一下全 $0$ 串 $len\le 3$ 的情况发现都符合。

这样 $g$ 可以直接 $O(1)$ 查询了，时间复杂度好像降到 $O(n^2)$ 了，似乎这个思路已经压榨的很彻底了，反正已经得到重要结论了。

:::success[错误原因]
相同的串可能存在不同的划分方式都满足，所以会算重。
:::

::::

考虑一个区间可以变成一个数的话是什么。根据观察特殊性质你可以猜测 $len\ge 4$ 的时候变成 $0,1$ 都可以。考虑怎么证明：你尝试把每个 $1$ 都变成 $0$ 就成全 $0$ 串了，手动分讨一下全 $0$ 串 $len\le 3$ 的情况发现都符合。

考虑 check 的性质。考虑有两个串 $A,B$，怎么判断 $A\to B$ 是否可行。考虑对 $B$ 的每一位在 $A$ 上匹配。不过不能每次直接从上一次匹配到的位置往匹配，一个例子是：$1001(01)$，一开始匹配是 $10(0)$，但是第二次应该是 $100(0)1(1)$，有时候应该往之前的决策里塞东西。根据刚才的性质应该很好发现之前那个段塞长度超过 $2$ 的东西一定仍然合法，只需要考虑塞 $1,2$ 是否合法。匹配到最后也同理，剩下那一段看看能不能直接塞进来。

容易发现一个序列对应的 check 状态是唯一的，所以直接 DP 不会算重。所以新的 DP 状态是 $f_{i,j}$ 表示匹配到原串的 $i$，后面两位是否能匹配的信息是 $j$。转移可以通过往后面添加 $0/1$ 来进行（转移可以暴力判断 $4$ 位，不过其实分析之后可以发现暴力判断 $3$ 位就是对的）。

:::info[一些我的理解，可以不看。]

其实这个 check 的过程相当于在自动机上跳，每个节点都表示一个不同的 check 状态（就是匹配到原串的位置、是否可以塞 $1,2$ 个东西）。

这个 DP 就相当于是在自动机上 DP，所以状态也可以理解为 $f_i$ 是最后会匹配到点 $i$ 的串的个数。刻画一个串通过末尾加 $0/1$，也就是在往自动机的两个出边上走。原先那个状态只不过为了方便直接用几个不同的数表示这个 $i$。

最后复杂度是因为自动机边数是 $O(n)$。

不过剩下有些题解理解成这是 DP of DP 也并完全没有道理。因为绝大多数 DP 都相当于一个自动机。

:::

时间复杂度 $O(Tn)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=2e5+1,p=998244353;
int T,n,f[N][2][2],ans;
string s;
void clear(){
    ans=0;
    for(int i=0;i<=n;i++)
        for(int j=0;j<2;j++)
            for(int k=0;k<2;k++)
                f[i][j][k]=0;
    return;
}
bool check(string s,int val){
    if(val)
        return s!="0"&&s!="01"&&s!="10"&&s!="11"&&s!="000"&&s!="101"&&s!="111";
    else
        return s!="1"&&s!="00"&&s!="010";
}
bool check(int l,int r,int val){
    if(l>r||r>n)
        return 0;
    if(r-l+1>3)
        return 1;
    return check(s.substr(l,r-l+1),val);
}
array<int,3>nxtpos(int pos,int x,int y,int val){
    int ret=pos+3,fl1,fl2;
    for(int i=pos+2;i>=pos+1;i--)
        if(check(pos+1,i,val)||(x&&check(pos+2,i,val))||(y&&check(pos+3,i,val)))
            ret=i;
    fl1=(check(pos+1,ret+1,val)||(x&&check(pos+2,ret+1,val))||(y&&check(pos+3,ret+1,val))),
    fl2=(check(pos+1,ret+2,val)||(x&&check(pos+2,ret+2,val))||(y&&check(pos+3,ret+2,val)));
    return{ret,fl1,fl2};
}
void task(){
    cin>>n>>s;
    s=' '+s;
    f[0][0][0]=1;
    for(int i=0;i<n;i++)
        for(int j=0;j<2;j++)
            for(int k=0;k<2;k++)
                for(int t=0;t<2;t++){
                    auto[a,b,c]=nxtpos(i,j,k,t);
                    if(a<=n)
                        (f[a][b][c]+=f[i][j][k])%=p;
                }
    for(int i=1;i<=n;i++)
        for(int j=0;j<2;j++)
            for(int k=0;k<2;k++)
                if(i<n-2||(i==n-2&&k)||(i==n-1&&j)||i==n)
                    (ans+=f[i][j][k])%=p;
    println("{}",ans);
    return clear();
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    for(cin>>T;T;T--)
        task();
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
