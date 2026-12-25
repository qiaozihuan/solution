我们将序列 $a$ 分成大小为 $sz$ 的块，假设第 $i$ 个元素在第 $z_i$ 块，第 $i$ 块的左端点是 $f_i$。

我们保持每一块的实际 $a$ 值都从小到大。令 $p_i$ 表示 $i$ 位置实际上是哪个元素，保证在同一个块内，$a_{p_{i-1}}\le a_{p_i}$。

维护：$a_i$（$a_i$ 的标记下传前的值），$b_i$（$a_i$ 的标记下传前的历史最大值），$c_i$（块 $i$ 的加法标记），$d_i$（块 $i$ 在上次标记下传之后的最大标记），$v_i$（$[b_{p_{f_{z_i}}},b_{p_i}]$ 的最大值）。

- 散点加之后要给它们所在的 $1\sim2$ 个块的 $p$ 重新排序。由于加上的值相同，我们记录下来块中加了 $x$ 的点和没加 $x$ 的点，将这两个数组归并即可。时间复杂度 $O(sz)$。
- 整块加直接改变 $c,d$ 的值即可。时间复杂度 $O(\frac{n}{sz})$。
- 散点求最大值直接在它们所在的 $1\sim2$ 个块中扫一下即可。时间复杂度 $O(sz)$。
- 整块求和要我们在每个块 $i$ 中二分最右边的满足 $a_{p_t}+c_i<x$ 的 $t$，然后答案 $s\to\max(s,a_t+d_i,v_t)$。时间复杂度 $O(\frac{n\log n}{sz})$。

取 $sz=\sqrt{n\log n}$，得到总时间复杂度 $O(m\sqrt{n\log n})$，空间复杂度 $O(n)$，最大点 22s 左右。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll inf=1e18,sz=2000,_=5e5+5;
ll a[_],A[_],b[_],B[_],ca,cb,c[_],d[_],f[_],p[_],n,m,v[_],z[_];
inline bool cmp(ll x,ll y){
	return a[x]<a[y];
}
inline void pud(ll x){
	for(ll i=f[x];i<f[x+1];i++){
		b[p[i]]=max(b[p[i]],a[p[i]]+d[x]);a[p[i]]+=c[x];
		if(i==f[x])v[i]=b[p[i]];
		else v[i]=max(v[i-1],b[p[i]]);
	}
	c[x]=d[x]=0;
}
inline void upd(ll x){
	ll i=1,j=1,k=f[x];
	while(i<=ca&&j<=cb)
		if(a[A[i]]<=a[B[j]])p[k++]=A[i++];
		else p[k++]=B[j++];
	while(i<=ca)p[k++]=A[i++];
	while(j<=cb)p[k++]=B[j++];
	for(i=f[x];i<f[x+1];i++)
		if(i==f[x])v[i]=b[p[i]];
		else v[i]=max(v[i-1],b[p[i]]);
	ca=cb=0;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(ll i=1;i<=n;i++)cin>>a[i],z[i]=(i-1)/sz+1,p[i]=i,b[i]=-inf;
	for(ll i=1;i<=z[n];i++)f[i]=(i-1)*sz+1;f[z[n]+1]=n+1;
	for(ll i=1;i<=z[n];i++)sort(p+f[i],p+f[i+1],cmp),pud(i);
	for(ll o,l,r,x,s;m;m--){
		cin>>o>>l>>r>>x;s=-inf;
		if(o==1){
			if(z[l]==z[r]){
				pud(z[l]);
				for(ll i=f[z[l]];i<f[z[l]+1];i++)
					if(p[i]>=l&&p[i]<=r)A[++ca]=p[i],a[p[i]]+=x,b[p[i]]=max(b[p[i]],a[p[i]]);
					else B[++cb]=p[i];
				upd(z[l]);
			}else{
				pud(z[l]);pud(z[r]);
				for(ll i=f[z[l]];i<f[z[l]+1];i++)
					if(p[i]>=l)A[++ca]=p[i],a[p[i]]+=x,b[p[i]]=max(b[p[i]],a[p[i]]);
					else B[++cb]=p[i];
				upd(z[l]);
				for(ll i=z[l]+1;i<z[r];i++)c[i]+=x,d[i]=max(d[i],c[i]);
				for(ll i=f[z[r]];i<f[z[r]+1];i++)
					if(p[i]<=r)A[++ca]=p[i],a[p[i]]+=x,b[p[i]]=max(b[p[i]],a[p[i]]);
					else B[++cb]=p[i];
				upd(z[r]);
			}
		}else{
			if(z[l]==z[r]){
				pud(z[l]);
				for(ll i=f[z[l]];i<f[z[l]+1];i++)
					if(p[i]>=l&&p[i]<=r&&a[p[i]]<x)s=max(s,b[p[i]]);
			}else{
				pud(z[l]);pud(z[r]);
				for(ll i=f[z[l]];i<f[z[l]+1];i++)
					if(p[i]>=l&&a[p[i]]<x)s=max(s,b[p[i]]);
				for(ll i=z[l]+1,t,L,R,Z;i<z[r];i++){
					for(L=f[i],R=f[i+1]-1,t=-1;L<=R;)
						if(a[p[Z=L+R>>1]]+c[i]<x)t=Z,L=Z+1;
						else R=Z-1;
					if(~t)s=max(s,max(a[p[t]]+d[i],v[t]));
				}
				for(ll i=f[z[r]];i<f[z[r]+1];i++)
					if(p[i]<=r&&a[p[i]]<x)s=max(s,b[p[i]]);
			}
			if(s==-inf)cout<<"-inf\n";
			else cout<<s<<'\n';
		}
	}
	return 0;
}
```

#### 一个基于基数排序的 $O(m\sqrt n)$ 做法。

考虑如何优化掉二分。不难发现我们可以在重构的时候预处理出所有 $O(\frac{mn}{sz})$ 个二分的答案，但是这样空间不允许。注意到本题不强制在线，并且所有修改和查询互不干扰，我们不妨将修改和查询离线下来，针对每一块进行考虑，先将所有要二分的 $x_j-c_i$ 记录在它前一次重构中，对于每一次重构基数排序，然后再从头扫一遍记录所有二分的答案。总时间复杂度 $O(m\sqrt n)$，空间复杂度 $O(n+m)$。
