注意一个路径必然形如：

```
_____          —————
|                  |
|                  |
___________________
```

可以对每个人处理 $L_i,R_i$，表向左/右走再回到原位可以得到的最大贡献。

设 $c_i$ 表示每个人前面的塔个数，那么 $(l,r)$ 组 CP 的贡献就是 $-a_r+f_c{r}+a_l-fc_{l}$，可以拆为两边，设 $f_{i,j}$ 表示考虑排序后前 $i$ 人，剩 $j$ 人需要和后面匹配的最大贡献，$\mathcal{O}(n^2)$ 是简单的。

转移形如 $f_{i,j}=\max(f_{i-1,j-1}+X,f_{i-1,j+1}+Y)$，感觉就很像 slope trick，打表 $f$ 有意义的位置后，发现可以 slope trick，差分数组单调不降，可以用优先队列维护。

继续观察，发现每次 $i\to i+1$，只需要插入 $X-Y$，若 $i$ 为奇数再把最大值删除，再维护 $f_{i,i\bmod 2}$ 即可。

注意开 `int128`。

```c++
#include<bits/stdc++.h>
#define ull unsigned long long
#define int __int128
#define p_b push_back
#define m_p make_pair
#define pii pair<int,int>
#define fi first
#define se second
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
#define gcd __gcd
#define lowbit(x) (x&(-x))
// #define __int128 long long
using namespace std;
int rd(){
    int x=0,f=1; char ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar())if (ch=='-') f=-1;
    for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
void write(int x){
    if(x<0) putchar('-'),x*=-1;
    if(x>9) write(x/10);
    putchar('0'+x%10);
}
const int N=2e5+5,M=2e5+5;
const __int128 INF=2e18;
int n,m,p[N+M],a[N+M],F,L[N],R[N],c[N];
__int128 Max(__int128 x,__int128 y){
    if(x>y) return x;
    return y;
}
void solve(){
    n=rd(),m=rd()+n,F=rd();
    for(int i=1;i<=m;i++) a[i]=rd(),p[i]=i;
    sort(p+1,p+1+m,[&](int &x,int &y){return a[x]<a[y];});
    priority_queue<int> q;int tag=0;
    for(int _=1,s=0;_<=m;_++){
        int i=p[_];
        if(i>n) q.push(2*a[i]-tag),tag+=F,s++;
        else L[i]=(q.empty()?0ll:(Max(0ll,q.top()+tag-2*a[i]))),c[i]=s;
    }
    while(!q.empty()) q.pop();tag=0;
    for(int _=m;_;_--){
        int i=p[_];
        if(i>n) q.push(-2*a[i]-tag),tag+=F;
        else R[i]=(q.empty()?0ll:(Max(0ll,q.top()+tag+2*a[i])));
    }
    __int128 f0=0,f1;
    while(!q.empty()) q.pop();
    for(int _=1,cnt=0;_<=m;_++){
        int i=p[_];
        if(i>n) continue;
        cnt++;
        int X=R[i]-a[i]+c[i]*F,Y=L[i]+a[i]-c[i]*F;
        if(!q.empty())f1=(__int128)q.top()+f0;
        else f1=-INF;
        if(cnt&1) f0=Max(f0+Y,f1+X);
        else f0+=(__int128)X;
        q.push(Y-X);
        if(cnt&1) q.pop();
    }
    write(f0);puts("");
    //差分数组递减
    for(int i=1;i<=n;i++)c[i]=0;
}
signed main(){
    int T=rd();
    while(T--)solve();
    return 0;
}

```
