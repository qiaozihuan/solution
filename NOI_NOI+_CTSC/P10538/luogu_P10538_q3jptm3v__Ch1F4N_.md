这咋成了我第一个写的二分队列处理决策单调性 dp，不知道 APIO2024 之前学一下这个最后结果会不会不一样。

首先观察到 $A_i < B_i$ 代表转移无环，最短路是假的，直接按照时间顺序 dp 即可。

然后因为转移的限制大多数在边上，我们直接对着边 dp，也就是设计状态 $dp_i$ 表示抵达点 $Y_i$ 且处理了可以在时间 $[1,B_i]$ 内的所有吃饭的最小代价。

观察一下吃饭会造成代价当且仅当从边 $i$ 转移到边 $j$ 时，吃饭区间被 $(B_i,A_j)$ 完全包含。

不妨 $cost(l,r)$ 表示被区间 $(l,r)$ 包含的吃饭区间的数量，可以写出转移 $dp_i = \min_{B_j \leq A_i,Y_j = X_i}(dp_j + T_{X_i} \times cost(B_j,A_i)) + C_i$。

然后再观察一下，转移中特殊的项是 $dp_j + T_{x_i} \times cost(B_j,A_i)$，由于转移到不同点的代价只取决于 $A_i$，所以不妨 $f_{i} = \min(dp_j + T \times cost(B_j,i))$，由于 $cost(l,r)$ 可以看作是一个区间内所有子区间的贡献，所以其满足四边形不等式，也就是 $f_i$ 满足决策单调性。

不妨 $p_i$ 表示 $f_i$ 的最优决策点，从前往后考虑每个前缀，每个前缀均有决策单调性，所以从前往后考虑每个前缀时固定下标 $i$ 满足 $p_i$ 递增，考虑同一个前缀时 $p_i$ 关于下标 $i$ 也是递增，所以一个点会贡献到的点是一个区间并且每个决策都只会被后面的决策反超，考虑对于每个点用一个队列维护决策，每个决策在队列中形如一个三元组 $(i,l,r)$ 表示这个决策为 $i$，其贡献到的区间是 $[l,r]$。

新加入一个决策时从队列末尾向前考虑，假若末尾决策完全比新决策劣（对于任意 $l \leq j \leq i$ 用新决策转移都更优）就直接弹出，完全比新决策优就将新决策放到末尾，否则由于每个点贡献到的点是一段区间，我们可以将末尾决策的区间分裂开来，找这个分裂的分界点的过程可以使用二分。

转移到一个状态时直接将队首所有过时也就是满足 $r<A_i$ 的决策丢掉，再取队首转移即可。

快速求解 $cost(l,r)$ 考虑使用主席树即可做到 $O(n \log^2 n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 5e5+114;
int tr[maxn*33],ls[maxn*33],rs[maxn*33];
int root[maxn],cnt,b[maxn],tot;
vector<int> P[maxn];
void ins(int lst,int &cur,int lt,int rt,int pos){
	cur=++cnt;
	tr[cur]=tr[lst]+1;
	int mid=(lt+rt)>>1;
	if(lt==rt) return ;
	if(pos<=mid){
		rs[cur]=rs[lst],ins(ls[lst],ls[cur],lt,mid,pos);
	}else{
		ls[cur]=ls[lst],ins(rs[lst],rs[cur],mid+1,rt,pos);
	}
}
int ask(int cur,int lt,int rt,int l,int r){
	if(rt<l||r<lt||cur==0) return 0;
	if(l<=lt&&rt<=r) return tr[cur];
	int mid=(lt+rt)>>1;
	return ask(ls[cur],lt,mid,l,r)+ask(rs[cur],mid+1,rt,l,r);
}
int query(int L,int R){
	L++,R--;
	if(L>R) return 0;
	return ask(root[R],1,tot,L,R)-ask(root[L-1],1,tot,L,R);
}
vector< pair<int,pair<int,int> > > V[maxn];
int head[maxn];
long long dp[maxn];
vector<int> work[maxn],trans[maxn];
long long solve(int n, int m, int w, std::vector<int> T,std::vector<int> X, std::vector<int> Y,std::vector<int> A, std::vector<int> B, std::vector<int> C,std::vector<int> L, std::vector<int> R){
	for(int x:A) b[++tot]=x;
	for(int x:B) b[++tot]=x;
	for(int x:L) b[++tot]=x;
	for(int x:R) b[++tot]=x;
	sort(b+1,b+tot+1);
	for(int i=0;i<m;i++){
		int l=1,r=tot+1;
		while(l+1<r){
			int mid=(l+r)>>1;
			if(A[i]>=b[mid]) l=mid;
			else r=mid;
		}
		A[i]=l;
	}
	for(int i=0;i<m;i++){
		int l=1,r=tot+1;
		while(l+1<r){
			int mid=(l+r)>>1;
			if(B[i]>=b[mid]) l=mid;
			else r=mid;
		}
		B[i]=l;
	}
	for(int i=0;i<w;i++){
		int l=1,r=tot+1;
		while(l+1<r){
			int mid=(l+r)>>1;
			if(L[i]>=b[mid]) l=mid;
			else r=mid;
		}
		L[i]=l;
	}
	for(int i=0;i<w;i++){
		int l=1,r=tot+1;
		while(l+1<r){
			int mid=(l+r)>>1;
			if(R[i]>=b[mid]) l=mid;
			else r=mid;
		}
		R[i]=l;
	}
	for(int i=0;i<w;i++){
		P[R[i]].push_back(L[i]);
	}
	for(int i=1;i<=tot;i++){
		int lst=root[i-1];
		for(int x:P[i]){
			int New=0;
			ins(lst,New,1,tot,x);
			lst=New;
		}
		root[i]=lst;
	}
 	for(int i=0;i<m;i++) dp[i]=1e18;
	for(int i=0;i<m;i++){
		work[A[i]].push_back(i);
	}
	for(int i=1;i<=tot;i++){
		for(int id:trans[i]){
            int u=Y[id];
            while(head[u]<V[u].size()&&V[u][head[u]].second.second<i){
                head[u]++;
            }
            if(head[u]<V[u].size()) V[u][head[u]].second.first=max(V[u][head[u]].second.first,i);
			while(head[u]<V[u].size()){
				int ch=V[Y[id]].back().first,l=V[u].back().second.first,r=V[u].back().second.second;
				if(dp[id]+1ll*T[u]*query(B[id],r)>dp[ch]+1ll*T[u]*query(B[ch],r)){
					break;
				}
				else if(dp[id]+1ll*T[u]*query(B[id],l)<=dp[ch]+1ll*T[u]*query(B[ch],l)){
					V[u].pop_back();
				}else{
					int lt=l,rt=r;
					while(lt+1<rt){
						//找出最靠前 id 决策更优的点
						int mid=(lt+rt)>>1;
						if(dp[id]+1ll*T[u]*query(B[id],mid)<=dp[ch]+1ll*T[u]*query(B[ch],mid)) rt=mid;
						else lt=mid;
					}
					V[u][V[u].size()-1].second.second=rt-1;
					break;
				}
			}
            if(head[u]>=V[u].size()){
                V[u].push_back(make_pair(id,make_pair(i,tot)));
            }else if(V[u].back().second.second+1<=tot) V[u].push_back(make_pair(id,make_pair(V[u].back().second.second+1,tot)));
		}
		for(int id:work[i]){
		    int u=X[id];
			while(head[u]<V[u].size()&&V[u][head[u]].second.second<i) head[u]++;
			if(head[u]<V[u].size()) V[u][head[u]].second.first=max(V[u][head[u]].second.first,i);
			if(head[u]<V[u].size()){
				int ch=V[u][head[u]].first;
				dp[id]=min(dp[id],dp[ch]+1ll*T[u]*query(B[ch],A[id])+C[id]);
			}
            if(X[id]==0) dp[id]=min(dp[id],1ll*C[id]+1ll*query(0,A[id])*T[0]);
            trans[B[id]].push_back(id);
		}
	}
	long long ans=1e18;
	for(int i=0;i<m;i++){
		if(Y[i]==n-1) ans=min(ans,dp[i]+1ll*query(B[i],tot+1)*T[n-1]);
	}
	return (ans<1e18?ans:-1);
}
```
