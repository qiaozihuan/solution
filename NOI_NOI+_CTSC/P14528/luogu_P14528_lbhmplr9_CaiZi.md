先考虑没有 $H$ 的限制时该怎么做。

我们从 $l$ 出发，若当前在位置 $L$，其右边第一个 $\ge h_L$ 的数为 $h_i$。若满足 $i\le r$，则统计这一段中的答案（为下面式子），然后令 $L\gets i$。
$$h_L\times(i-L-1)-\sum_{k=L+1}^{i-1}h_k$$
然后 $r$ 出发，若当前在位置 $R$，其左边第一个 $\ge h_R$ 的数为 $h_i$。若满足 $i\ge l$，则统计这一段中的答案（类似于上面式子），然后令 $R\gets i$。为了避免算重，我们过程中不能让 $R<L$。

考虑优化这个过程，使用倍增求出从某个位置向左/右跳 $2^j$ 次后到达的位置，以及这 $2^j$ 段的答案的和。

再考虑有 $H$ 的限制时该怎么做。

同样按照上面的方法跳，不过跳的时候还要求 $h_i\le H$。若最终 $L=R$ 或 $L+1=R$，说明 $H$ 没有照成影响，按照上面的方法处理。否则，说明 $[L+1,R-1]$ 中的每个位置，其水面高度要么为 $0$，要么为 $H$。我们需要求 $i\in[L+1,R-1]$ 中满足 $h_i\le H$ 的 $H-h_i$ 的和。

使用主席树求出区间内 $\le$ 某个数的 $h_i$ 个数，以及 $h_i$ 的和即可。

代码展示（代码中大小写的 $l,r$ 的含义是对调的）（未经过卡常但能过）：
```cpp
#include<bits/stdc++.h>
#define int long long
#define mid (L+R>>1)
#define K 1000000000
using namespace std;
int n,q,e,H,l,r,rt[500001],ls[20000001],rs[20000001],sum[20000001],cnt[20000001],id,h[500001],s[500001],a[500001][19],b[500001][19],x[500001][19],y[500001][19],res,ans;
stack<int>t;
inline void update(int& u,int v,int L,int R,int p){
	id++;
	u=id;
	ls[u]=ls[v];
	rs[u]=rs[v];
	if(L==R){
		sum[u]=sum[v]+p;
		cnt[u]=cnt[v]+1;
		return;
	}
	if(p<=mid){
		update(ls[u],ls[v],L,mid,p);
	}
	else{
		update(rs[u],rs[v],mid+1,R,p);
	}
	sum[u]=sum[ls[u]]+sum[rs[u]];
	cnt[u]=cnt[ls[u]]+cnt[rs[u]];
}
inline int query1(int u,int L,int R,int p){
	if(R<=p){
		return cnt[u];
	}
	int w=query1(ls[u],L,mid,p);
	if(p>mid){
		w+=query1(rs[u],mid+1,R,p);
	}
	return w;
}
inline int query2(int u,int L,int R,int p){
	if(R<=p){
		return sum[u];
	}
	int w=query2(ls[u],L,mid,p);
	if(p>mid){
		w+=query2(rs[u],mid+1,R,p);
	}
	return w;
}
signed main(){
	int L,R;
	cin.tie(nullptr)->sync_with_stdio(0);
	cin>>n>>q>>e;
	for(int i=1;i<=n;i++){
		cin>>h[i];
		s[i]=s[i-1]+h[i];
		update(rt[i],rt[i-1],1,K,h[i]);
	}
	for(int i=1;i<=n;i++){
		while(!t.empty()&&h[i]>=h[t.top()]){
			a[t.top()][0]=i;
			x[t.top()][0]=h[t.top()]*(i-t.top()-1)-(s[i-1]-s[t.top()]);
			t.pop();
		}
		t.push(i);
	}
	for(int i=n;i>=1;i--){
		for(int j=1;j<=18;j++){
			a[i][j]=a[a[i][j-1]][j-1];
			x[i][j]=x[i][j-1]+x[a[i][j-1]][j-1];
		}
	}
	while(!t.empty()){
		t.pop();
	}
	for(int i=n;i>=1;i--){
		while(!t.empty()&&h[i]>=h[t.top()]){
			b[t.top()][0]=i;
			y[t.top()][0]=h[t.top()]*(t.top()-i-1)-(s[t.top()-1]-s[i]);
			t.pop();
		}
		t.push(i);
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=18;j++){
			b[i][j]=b[b[i][j-1]][j-1];
			y[i][j]=y[i][j-1]+y[b[i][j-1]][j-1];
		}
	}
	while(q--){
		cin>>L>>R>>H;
		L^=e*res;
		R^=e*res;
		H^=e*res;
		l=L;
		r=R;
		res=0;
		for(int j=18;j>=0;j--){
			if(a[l][j]!=0&&a[l][j]<=R&&h[a[l][j]]<=H){
				res+=x[l][j];
				l=a[l][j];
			}
		}
		if(a[l][0]!=0&&a[l][0]<=R&&h[l]<=H){
			res+=x[l][0];
			l=a[l][0];
		}
		for(int j=18;j>=0;j--){
			if(b[r][j]!=0&&b[r][j]>=l&&h[b[r][j]]<=H){//b[r][j]>=L可以不写
				res+=y[r][j];
				r=b[r][j];
			}
		}
		if(b[r][0]!=0&&b[r][0]>=l&&h[r]<=H){
			res+=y[r][0];
			r=b[r][0];
		}
		if(l+1<=r-1){
			res+=(query1(rt[r-1],1,K,H)*H-query2(rt[r-1],1,K,H))-(query1(rt[l],1,K,H)*H-query2(rt[l],1,K,H));
		}
		ans^=res;
	}
	cout<<ans;
	return 0;
}
```
