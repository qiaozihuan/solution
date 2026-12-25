经常写数位 DP 题有利于身体健康。

## 题面

求 $[l,r]$ 间数位中包含集合 $S$ 的所有元素却不包含集合 $T$ 的任意一元素的数字之和。

## 题解

看到大范围的计数问题首选数位 DP。

数位 DP 要判断数满不满足条件，而 $S$ 和 $T$ 在题目中不固定，所以条件总是在变换，那如何判断枚举到的数满不满足条件呢？

因为 $S$ 和 $T$ 中元素最大值不超过 $9$，所以可以考虑将这两个集合状态压缩成一个二进制数的形式。

这时就可以思考：将枚举到的数各个位出现的数集 $D$ 也进行状态压缩，再判断 $S$ 是否为 $D$ 的子集且 $T$ 和 $D$ 有没有交集就行了。

然后这个题目要求各个数字的和，我们如何来处理这个和呢？

可以考虑从各个数位出发，用 $sum$ 和 $cnt$ 记录到第 $i$ 位数集为 $D$ 的满足条件的数字数量和数字和，进行记忆化搜索。

假设说枚举到第 $i$ 位，那么可以记录假设第 $i$ 位为 $x$ 的满足条件的数字数量和方案数，那么对答案的贡献为 $sum_{i-1,D \cup x}+x \times cnt_{i-1,D \cup x} \times 10^{i-1}$。

然后注意处理前导 $0$ 和卡常，套记忆化搜索数位 DP 模板即可。

## 代码

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int t;
ll E[15];
int a[15];
int p,q,n,m;
ll l,r;
struct digit {
    ll sum,cnt;
} f[15][2000];
ll read() {
    char ch=getchar();
    ll x=0;
    while(!isdigit(ch)) ch=getchar();
    while(isdigit(ch)) x=x*10+ch-'0',ch=getchar();
    return x;
}
void write(ll x) {
    if(x>9) write(x/10);
    putchar(x%10+'0');
    return;
}
digit dfs(int k,int d,bool lim,bool qd) {
    if(q&d) {
        digit s;
        s.sum=s.cnt=0;
        return s;
    }
    if(!k) {
        digit s;
        s.sum=0,s.cnt=(((p&d)==p)&&((q&d)==0));
        return s;
    }
    if(!lim&&!qd&&f[k][d].sum!=-1) return f[k][d];
    int end=lim?a[k]:9;
    digit x,ret;
    ret.cnt=ret.sum=0;
    for(ll i=0;i<=end;i++) {
        if(qd&&i==0) x=dfs(k-1,d,lim&&(i==end),1);
        else x=dfs(k-1,d|(1<<i),lim&&(i==end),0);
        ret.cnt+=x.cnt,ret.sum+=x.sum+i*x.cnt*E[k];
    }
    if(!lim&&!qd) f[k][d]=ret;
    return ret;
}
ll ask(ll x) {
    memset(f,-1,sizeof f);
    int cnt=0;
    while(x) a[++cnt]=x%10,x/=10;
    return dfs(cnt,0,1,1).sum;
}
void init() {
    E[1]=1;
    for(int i=2;i<=12;i++) E[i]=E[i-1]*10;
    return;
}
int main() {
    init();
    t=read();
    while(t--) {
        q=p=0;
        l=read(),r=read(),n=read(); 
        for(int i=1;i<=n;i++) p|=(1<<read());
        m=read();
        for(int i=1;i<=m;i++) q|=(1<<read());
        if(!n&&!m) write((l+r)*(r-l+1)/2);
        else write(ask(r)-ask(l-1));
        putchar('\n');
    }
    return 0;
}
```
