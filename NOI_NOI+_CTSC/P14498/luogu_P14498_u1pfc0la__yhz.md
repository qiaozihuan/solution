考虑求出这个路径的顺序再得到距离。

根据题意可以得到

$$
\text{dist}(q_i, q_k)>\text{dist}(q_i, q_j)\\
\text{dist}(q_i, q_k)>\text{dist}(q_j, q_k)
$$

如果找到了 $q_1$，于是 $\text{dist}(q_1, q_k)>\text{dist}(q_1, q_j)$，于是我们按照剩下点到 $q_1$ 的距离排序即可。

---

结论：$q_1$ 和 $q_n$ 一定是最远点对。

证明：

假设 $\{q_1,q_n\}\not=\{q_x,q_y\}$，其中 $1\le x<y\le n$（$x=1$ 与 $y=n$ 不同时成立）

- 若 $x>1$，取三元组 $(1,x,y)$，则 $\text{dist}(q_1,q_y)>\text{dist}(q_x, q_y)$，矛盾
- 若 $y<n$，取三元组 $(x,y,n)$，则 $\text{dist}(q_x,q_n)>\text{dist}(q_x, q_y)$，矛盾

于是 $q_1$ 和 $q_n$ 一定是最远点对。

---

写一个 [最远点对](https://www.luogu.com.cn/problem/P16223) 板子然后排序就做完了

```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
ll rd(){ll x=0,f=1;char c=getchar();
	while(!isdigit(c)){if(c=='-')f=-1;c=getchar();}
	while(isdigit(c))x=x*10+c-'0',c=getchar();return x*f;}
struct dat{ll x,y;}a[200005];
ll dis(dat a,dat b){ll x=a.x-b.x,y=a.y-b.y;return x*x+y*y;}
dat operator-(dat a,dat b){return {a.x-b.x,a.y-b.y};}
ll wai(dat a,dat b){return a.x*b.y-a.y*b.x;}
ll n,b[200005],p,c[200005],q;
int main(){
	n=rd();F(i,1,n)a[i].x=rd(),a[i].y=rd();
	
	sort(a+1,a+n+1,[](dat a,dat b){return a.x==b.x?a.y<b.y:a.x<b.x;});
	F(i,1,n){
		while(p>1&&wai(a[i]-a[b[p]],a[b[p]]-a[b[p-1]])>=0)p--;
		while(q>1&&wai(a[i]-a[c[q]],a[c[q]]-a[c[q-1]])<=0)q--;
		b[++p]=c[++q]=i;
	}
	for(ll i=q-1;i;i--)b[++p]=c[i];
//	F(i,1,p-1)cout<<a[b[i]].x<<' '<<a[b[i]].y<<" "<<i<<"\n";
	q=2;ll f=1,mx=0;
	F(i,1,p-1){
		dat o=a[b[i+1]]-a[b[i]];
		while(q!=i&&abs(wai(o,a[b[q+1]]-a[b[i+1]]))>abs(wai(o,a[b[q]]-a[b[i+1]])))
			{q++;if(q==p)q=1;}
		ll w=max(dis(a[b[i]],a[b[q]]),dis(a[b[i+1]],a[b[q]]));
		if(w>mx)mx=w,f=b[q];
	}
	if(f>1)swap(a[1],a[f]);
//	cout<<a[1].x<<' '<<a[1].y<<"\n";
	sort(a+2,a+n+1,[](dat u,dat v){return dis(a[1],u)<dis(a[1],v);});
	double s=0;
	F(i,2,n)s+=sqrt(dis(a[i-1],a[i]));
	printf("%.10lf",s);
	return 0;
}
```
