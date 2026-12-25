无脑生成函数，设 $S_i$ 表示 $S$ 中第 $i$ 个数，我们可以得到：

$$\prod (1+x^{S_i})=\sum F_ix^{E_i}$$

考虑都是非负数的部分分，首先发现每个 $0$ 元素都会对系数造成 $2$ 的贡献，所以不妨先将所有系数公因数中 $2$ 的幂次除掉，这样就不用考虑 $S$ 中就存在 $0$ 的情况。

继续观察性质，我们发现 $\sum F_i$ 实际上是 $2^{|S|}$，所以 $|S|$ 是对数级别。

考虑如何将一个多项式拆分成若干个形如 $(1+x^P)$ 的二项式之积。假设除了常数项外第一个系数非 $0$ 的项的指数为 $P$，发现 $(1+x^P)$ 一定是其中一个二项式。这是因为如果没有 $(1+x^P)$，要么无法凑出 $(1+x^P)$，要么会出现指数更小的二项式。

于是，像上面这样重复 $|S|$ 次，即可拆分出所有二项式。此时所有二项式的指数构成的集合即为 $S$。因为二项式一共有 $|S|$ 个，所以这部分的复杂度是 $O(P|S|)$。

考虑存在负数的情况，此时多项式会出现比常数项次数更小的项，所以无法像上面那样拆分。

不妨取其中最小的次数 $m$，将整个多项式右移 $-m$ 位，也就是整体乘 $x^{-m}$。此时所有指数都变为非负，可以按照与上面同样方法拆分二项式。这样求出来的二项式指数构成的集合，实际上是 $S$ 中所有数的绝对值构成的集合。

所以我们分配 $x^{-m}$ 这个项，发现只有可能是某些 $(1+x^{P})$ 除掉一个 $x^P$ 后变为 $(x^{-P}+1)$，也就是 $S$ 中 $P$ 变为负数。

等价的，如果 $(1+x^P)$ 这一项可以变成负数，当且仅当存在一种分配方案包含这一项且所有指数之和为 $-m$。

考虑背包，因为子集和的性质，只需要考虑出现过的数就可以得到正确的背包。这样贪心求出字典序最小的方案即可。这部分背包的复杂度是 $O(P|S|)$，所以总复杂度为 $O(P|S|)$。

~~~cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e4+5;
const int M=70;

int read(){
    int s=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        s=s*10+c-'0';
        c=getchar();
    }
    return s*f;
}

int n;
struct node{
    int x,y;
    bool operator<(const node& t)const{
        return x<t.x;
    }
}a[N];
int f[M];
unordered_map<int,int> mp;
int g[M][N];
int tot0;
void print(int i,int x){
    if(i==0){
        if(~tot0)
            while(tot0--)printf("0 ");
        return;
    }
    int r=x-f[i];
    if(r>=0&&g[i-1][mp[r]]){
        printf("%lld ",-f[i]);
        print(i-1,r);
    }else{
        print(i-1,x);
        printf("%lld ",f[i]);
    }
}
int lowbit(int x){return x&(-x);}
void solve(int _){
    n=read();
    mp.clear();
    int mxn=0,tot=0,sum=0,p2=1e18;
    for(int i=1;i<=n;i++){
        a[i].x=read();
        mxn=min(mxn,a[i].x);
    }
    for(int i=1;i<=n;i++){
        a[i].y=read();
        p2=min(p2,lowbit(a[i].y));
        sum+=a[i].y;
    }
    sum/=p2;
    for(int i=1;i<=n;i++)a[i].y/=p2;
    tot0=0;while((1ll<<tot0)<p2)tot0++;
    int m=0;while((1ll<<m)<sum)m++;
    sort(a+1,a+1+n);mxn=-mxn;
    for(int i=1;i<=n;i++)mp[a[i].x+=mxn]=i;
    for(int i=1;i<=m;i++){
        int p=2;
        while(p<=n&&!a[p].y)p++;
        f[i]=a[p].x;
        for(int j=1;j<=n;j++)
            if(a[j].y){
                int r=a[j].x+a[p].x;
                if(mp.count(r))a[mp[r]].y-=a[j].y;
            }
    }
    memset(g,0,sizeof(g));
    g[0][1]=1;
    for(int i=1;i<=m;i++){
        int w=f[i];
        for(int j=1;j<=n;j++)
            g[i][j]|=g[i-1][j];
        for(int j=n;j>=1;j--){
            int r=a[j].x-f[i];
            if(r<0)break;
            g[i][j]|=g[i-1][mp[r]];
        }
    }
    printf("Case #%lld: ",_);
    print(m,mxn);puts("");
}

signed main(){
    // freopen("sphinx.in","r",stdin);
    // freopen("sphinx.out","w",stdout);
    int T=read();
    for(int i=1;i<=T;i++)solve(i);
    return 0;
}


~~~
