### 思路

注意到 $a(\operatorname{lcm}(w_i,w_j))+a(\gcd(w_i,w_j))$ 就等于 $a(w_i)+a(w_j)$ 证明显然，因为 $\gcd(w_i,w_j)$ 有的质因子相当于 $w_i$ 和 $w_j$ 的质因子的交集，$\operatorname{lcm}(w_i,w_j)$ 有的质因子相当于 $w_i$ 和 $w_j$ 的质因子的并集，所以两者加起来相等。

令 $p_i$ 表示 $a(w_i)$ 。

原式等于 $\max\{\dfrac{m_j}{p_i+p_j}+k\}$ 。

把那个分数取倒数变成 $\dfrac{1}{\min\{\dfrac{p_i}{m_j}+\dfrac{p_j}{m_j}\}}+k$ 。

容易看出分母是个一次函数形式，直接李超线段树维护即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9') p=p*10+c-'0',c=getchar();return p*flg;}
int n,k,w[200010],p[200010],cnt;double m[200010];struct line{double k,b;}t[1000010];
int a(int x){int res=0;for(int i=2;i*i<=x;i++) if(!(x%i)){res+=i;while(!(x%i)) x/=i;}if(x!=1) res+=x;return res;}
double calc(int u,int x){return t[u].k*x+t[u].b;}
#define lson now<<1
#define rson now<<1|1
void insert(int now,int l,int r,int u){
	if(!p[now]){p[now]=u;return ;}int mid=(l+r)>>1;
	if(calc(u,mid)<calc(p[now],mid)) swap(u,p[now]);
	if(calc(u,l)<calc(p[now],l)) insert(lson,l,mid,u);
	if(calc(u,r)<calc(p[now],r)) insert(rson,mid+1,r,u);
}
double query(int now,int l,int r,int x){
	if(!p[now]) return 1e18;
	int mid=(l+r)>>1;double res=calc(p[now],x);if(x<=mid) return min(res,query(lson,l,mid,x));else return min(res,query(rson,mid+1,r,x));
}
signed main(){
	n=read();m[1]=read();k=read();for(int i=1;i<=n;i++) w[i]=a(read());double ans=m[1];
	t[1]={1.0/m[1],1.0*w[1]/m[1]};insert(1,0,2e5,1);for(int i=2;i<=n;i++) m[i]=1.0/query(1,0,2e5,w[i])+k,t[i]={1.0/m[i],1.0*w[i]/m[i]},insert(1,0,2e5,i),ans+=m[i];printf("%.9Lf",ans);
    return 0;
}
```
