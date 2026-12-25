# P11014 「ALFR Round 4」D 罪人的终幕

[题目传送门](https://www.luogu.com.cn/problem/P11014)

## 题解

~~感觉出题人本意是想卡双 $\log$ 的，但还是被我艹过去了~~。

鉴定为板子。先把数论皮剥掉，容易发现 $a(\operatorname{lcm}(w_i,w_j))+a(\operatorname{gcd}(w_i,w_j))=a(w_i)+a(w_j)$，那么我们直接记 $x_i=a(w_i)$，这个 $x$ 随便求。

考虑式子 $m_i=\max\{\dfrac{m_j}{x_i+x_j}\}+k=\max\{\dfrac{m_j-0}{x_j-(-x_i)}\}+k$，其实就是认为每个 $i$ 对应一个点 $(x_i,m_i)$，然后求与 $(-x_i,0)$ 构成的斜率最大的直线。这个显然维护凸包即可，而像本题这种式子是经典的 cdq 分治，于是直接做就完了。直接实现是小常数双 $\log$，或许需要十分精细的实现才能做到单 $\log$。

后来被 hack 数据给整成 wa 了，于是把为了提升精度把代码改成了下面这个鬼样子：

```cpp
//Date: 2024-08-30 14:24:32
#include<bits/stdc++.h>
using namespace std;
#define int long long
inline int rd() {
    int s=0,m=0;char ch=getchar();
    while(!isdigit(ch)) {if(ch=='-')m=1;ch=getchar();}
    while( isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
    return m?-s:s;
}
bool MBE;
namespace SOLVER {
int n,m,K,p[505],v[505],cnt,x[200005],id[200005];long double sum,y[200005];
void init(int N) {
	for(int i=2;i<=N;i++) {
		if(!v[i]) p[++cnt]=i;
		for(int j=1;j<=cnt&&i*p[j]<=N;j++) 
            {v[i*p[j]]=1;if(i%p[j]==0) break;}
	}
}
long double k(int i,int j) {return (y[i]-y[j])/(x[i]-x[j]);}
bool cmp(int i,int j) {return x[i]==x[j]?y[i]>y[j]:x[i]<x[j];}
int st[200005],top;
void solve(int l,int r) {
    if(l==r) return;int mid=(l+r)>>1;solve(l,mid);st[top=0]=0;
    for(int i=l;i<=mid;i++) {
        if(i!=l&&x[id[i]]==x[id[i-1]]) continue;
        while(top>=1&&(y[st[top]]-y[id[i]])*(x[st[top-1]]-x[st[top]])>(y[st[top-1]]-y[st[top]])*(x[st[top]]-x[id[i]])) top--;
        st[++top]=id[i];
    }
    for(int i=mid+1;i<=r;i++) {
        int ll=1,rr=top,pos=0;
        while(ll<=rr) {
            int mm=(ll+rr)>>1;
            if((y[st[mm-1]]-y[st[mm]])*(x[st[mm]]+x[id[i]])<=y[st[mm]]*(x[st[mm-1]]-x[st[mm]])) pos=mm,ll=mm+1;
            else rr=mm-1;
        }
        y[id[i]]=max(y[id[i]],y[st[pos]]/(x[st[pos]]+x[id[i]])+K);
    }
    solve(mid+1,r);sort(id+l,id+r+1,cmp);
}
void MAIN() {
    n=rd(),y[1]=rd(),K=rd();x[0]=0,y[0]=-1e18;
    for(int i=1;i<=n;i++) {
        int ret=rd();id[i]=i;
        for(int j=1;p[j]*p[j]<=ret;j++) if(ret%p[j]==0) 
            {while(ret%p[j]==0) ret/=p[j];x[i]+=p[j];}
        if(ret!=1) x[i]+=ret;
    }
    solve(1,n);
    for(int i=1;i<=n;i++) sum+=y[i];
    printf("%.10Lf\n",sum);
}
}
bool MED;
signed main() {
    SOLVER::init(500);
    for(int tt=1;tt;tt--) SOLVER::MAIN();
    cerr<<(&MBE-&MED)/1024<<" B, "<<1000*clock()/CLOCKS_PER_SEC<<" ms\n";
    return 0;
}
//183407.2374368
```

不过代码看个大概应该就行了吧。
