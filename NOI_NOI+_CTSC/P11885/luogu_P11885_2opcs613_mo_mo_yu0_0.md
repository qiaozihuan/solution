## solution

考虑这个性质的用处，对于 $i\to v_i$，我们发现，$\forall j\in (i,v_i)$，有 $v_j\le v_i$。因为 $v_i$ 我们肯定直接跳最好，所以说，如果想要跳 $[v_i,n]$ 的点，我们选择 $i\to v_i$。否则只能选 $i\to i+1$。

于是乎，我们考虑维护 $dis_j$ 表示当前跳到 $j$ 的答案。

对于 $v_i$，考虑 $i+1$ 到 $i$ 的变化。

- $j\in (i,v_i),dis_j\leftarrow dis_j+1$。

- $j\in [v_i,n],dis_j \leftarrow dis_j-dis_{v_i}+1$。

区间加减，求 $\le k$ 的数的个数，分块即可。

## code

```c++
#include<bits/stdc++.h>
using namespace std;

namespace Firefly{
	const int N=300005;
	int n,k,now,t;
	int v[N],h[N],a[N],b[N],dis[N],ans[N],id[N],L[N],R[N],tag[N],f[N];
	bool vis[N];
	void upd(int u,int w){
		bool flag=1;
		int x=id[u],mid=0,cnt=0;
		for(int i=L[x];i<=R[x];i++){
			if(f[i]==u){
				mid=i;
				break;
			}
		}
		dis[u]=w;
		for(int i=L[x];i<mid;i++){
			if(flag&&dis[u]<=dis[f[i]]){
				cnt++;
				h[cnt]=u;
				flag=0;
			}
			cnt++;
			h[cnt]=f[i];
		}
		for(int i=mid+1;i<=R[x];i++){
			if(flag&&dis[u]<=dis[f[i]]){
				cnt++;
				h[cnt]=u;
				flag=0;
			}
			cnt++;
			h[cnt]=f[i];
		}
		for(int i=L[x];i<=R[x];i++)f[i]=h[i-L[x]+1];
	}
	void add(int l,int w){
		int x=id[l];
		for(int i=l;i<=R[x];i++){
			vis[i]=1;
			dis[i]+=w;
		}
		int c0=0,c1=0;
		for(int i=L[x];i<=R[x];i++){
			if(vis[f[i]]){
				c0++;
				a[c0]=f[i];
			}else{
				c1++;
				b[c1]=f[i];
			}
		}
		int cnt=0,i=1,j=1;
		while(i<=c0&&j<=c1){
			if(dis[a[i]]<=dis[b[j]]){
				cnt++;
				h[cnt]=a[i];
				i++;
			}else{
				cnt++;
				h[cnt]=b[j];
				j++;
			}
		}
		while(i<=c0){
			cnt++;
			h[cnt]=a[i];
			i++;
		}
		while(j<=c1){
			cnt++;
			h[cnt]=b[j];
			j++;
		}
		for(int i=L[x];i<=R[x];i++)f[i]=h[i-L[x]+1];
		for(int i=l;i<=R[x];i++)vis[i]=0;
		for(int i=x+1;i<=id[n];i++)tag[i]+=w;
	}
	int get(int x,int w){
		w-=tag[x];
		if(dis[f[L[x]]]>w)return 0;
		if(dis[f[R[x]]]<=w)return R[x]-L[x]+1;
		int l=L[x],r=R[x],res=0;
		while(l<=r){
			int mid=(l+r)>>1;
			if(dis[f[mid]]<=w){
				res=mid;
				l=mid+1;
			}else r=mid-1;
		}
		return res-L[x]+1;
	}
	int ask(int l,int w){
		int x=id[l],res=0;
		for(int i=l;i<=R[x];i++)if(dis[i]+tag[x]<=w)res++;
		for(int i=x+1;i<=id[n];i++)res+=get(i,w);
		return res;
	}
	void main(){
		cin>>n>>k;
		for(int i=1;i<n;i++){
			cin>>v[i];
			f[i]=i;
		}
		f[n]=n;
		t=sqrt(n)/2+1;
		for(int i=1;i<=n;i++)id[i]=(i-1)/t+1;
		for(int i=1;i<=(n+t-1)/t;i++){
			L[i]=(i-1)*t+1;
			R[i]=min(i*t,n);
		}
		ans[n]=1;
		for(int i=n-1;i>=1;i--){
			int w=dis[v[i]]+tag[id[v[i]]]+now;
			now++;
			upd(i,-now-tag[id[i]]);
			add(v[i],-w);
			ans[i]=ask(i,k-now);
		}
		for(int i=1;i<=n;i++)cout<<ans[i]<<' ';
		cout<<'\n';
	}
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	Firefly::main();
	return 0;
}
```
