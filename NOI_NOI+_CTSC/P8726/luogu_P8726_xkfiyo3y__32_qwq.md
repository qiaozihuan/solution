定义 $f_i$ 表示到达 $i$ 的答案，dp 转移方程显然：$f_i\gets\min\{\dfrac{f_j}{2}+T_i\times T_j-F_j\}$，观察到 $T_i\times T_j$ 项，所以考虑斜优。

令 $Y(j)=\dfrac{f_j}{2}-F_j,X(j)=-T_j$，$f_i\gets\min\{Y(j)-T_iX(j)\}$。

注意 $X,Y$ 均不单调，那么可以先 cdq 再斜优，代码是 $O(n\log^2n)$ 的，精细实现可以做到 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
inline int read(){
	int res=0;
	char ch=getchar();
	while(ch<'0'||ch>'9') ch=getchar();
	while(ch>='0'&&ch<='9') res=(res<<1)+(res<<3)+(ch^'0'),ch=getchar();
	return res;
}
const int N=5e5+5;
int n,ql,qr,q[N],a[N],b[N],id[N];
ll f[N],ans;
inline ll Y(int i){ return f[i]/2-b[i]; }
inline int X(int i){ return -a[i]; }
inline double clac(int x,int y){ return X(x)==X(y)?1e20:(Y(x)-Y(y))*1.0/(X(x)-X(y)); }
inline bool cmp(int a,int b){ return X(a)<X(b)||(X(a)==X(b)&&Y(a)<Y(b)); }
void cdq(int l,int r){
	if(l==r) return;
	int mid=l+r>>1;
	cdq(l,mid);
	sort(id+l,id+mid+1,cmp),sort(id+mid+1,id+r+1,cmp);
	ql=1,qr=0;
	for(int i=l;i<=mid;++i){
		while(ql<qr&&clac(q[qr-1],q[qr])<clac(q[qr],id[i])) --qr;
		q[++qr]=id[i];
	}
	for(int i=mid+1;i<=r;++i){
		while(ql<qr&&clac(q[ql],q[ql+1])>a[id[i]]) ++ql;
		f[id[i]]=max(f[id[i]],f[q[ql]]/2+a[q[ql]]*a[id[i]]-b[q[ql]]);
	}
	for(int i=mid+1;i<=r;++i) id[i]=i;
	cdq(mid+1,r);
}
signed main(){
	n=read();
	for(int i=1;i<=n;++i) a[i]=read();
	for(int i=1;i<=n;++i) b[i]=read();
	for(int i=1;i<=n;++i) id[i]=i;
	memset(f,-0x3f,sizeof(f)),f[1]=0;
	cdq(1,n);
	for(int i=1;i<=n;++i) ans=max(ans,f[i]);
	printf("%lld\n",ans);
	return 0;
}
```
