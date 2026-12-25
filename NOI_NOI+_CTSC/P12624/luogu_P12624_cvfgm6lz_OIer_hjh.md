## P12624 [ICPC 2025 NAC] Humans vs AI 题解

考虑对于一个区间 $[l,r]$，AI 交换哪两个值对于人最不利。

1. 若所有 $a_i$ 都大于 $h_i$，那么 AI 不会交换。因为交换会使 AI 的分数变低，是利于人的。
2. 否则，AI 应该会交换使 $h_i-a_i$ 最大的 $h_i$ 和 $a_i$。这样，AI 的分数增加得最多，人的分数减少得最多。

也就是，AI 可以使自己的分数提高 $\max_{l\le i\le r}\max(h_i-a_i,0)$，使人的分数降低同样的值。记这个值为 $cost(l,r)$。

由于每个 $i$ 是独立的，可以预处理前缀和 $sum_{i,0},sum_{i,1}$，分别表示前 $i$ 个数人和 AI 得多少分。于是问题变成，有多少个区间 $[l,r]$，满足 $k\times(sum_{r,1}-sum_{l-1,1}+cost(l,r))\le sum_{r,0}-sum_{l-1,0}-cost(l,r)$。

整理一下，其实就是 $(k+1)cost(l,r)\le (sum_{r,0}-k\times sum_{r,1})-(sum_{l-1,0}-k\times sum_{l-1,1})$。

记 $t_i=sum_{i,0}-k\times sum_{i,1}$，也就是 $(k+1)cost(l,r)\le t_r-t_{l-1}$。于是这变成了一个点对的问题。

发现 $cost(l,r)$ 只和区间最值有关，考虑启发式分治。即每次找到当前分治区间中 $h_i-a_i$ 最大的 $i$，并处理所有跨过 $i$ 的区间。每次枚举短的那半边，那么根据启发式合并的复杂度，分治的复杂度就是 $O(n\log{n})$。

在分治时，发现相当于要询问某个区间中有多少个 $t_i$ 满足它大于等于或小于等于某个值。这个可以离线下来二维数点。总共有 $O(n\log{n})$ 个询问，于是复杂度为 $O(n\log^2{n})$，可以通过本题。

以下是代码。

```cpp
#include<iostream>
#include<vector>
#include<algorithm>
#define int long long
using namespace std;
const int N=2e5+5,M=6e6+5;
int n,k,T,tot;
int a[N],b[N],sum[N][2],t[N],f[30][N],Log[N],tmp[M],c[M];

void Add(int x,int v){
	for(;x<=T;x+=x&-x) c[x]+=v;
}

int Ask(int x){
	int res=0;
	for(;x;x-=x&-x) res+=c[x];
	return res;
}

int Val(int x){
	return lower_bound(tmp+1,tmp+T+1,x)-tmp;
}

void init(){
	Log[0]=-1;
	for(int i=1;i<=n;i++) f[0][i]=i,Log[i]=Log[i>>1]+1;
	for(int i=1;i<=Log[n];i++){
		for(int j=1;j+(1<<i)-1<=n;j++) f[i][j]=(a[f[i-1][j]]-b[f[i-1][j]]>a[f[i-1][j+(1<<i-1)]]-b[f[i-1][j+(1<<i-1)]])?f[i-1][j]:f[i-1][j+(1<<i-1)];
	}
} 

int ask(int l,int r){
	int k=Log[r-l+1];
	return a[f[k][l]]-b[f[k][l]]>a[f[k][r-(1<<k)+1]]-b[f[k][r-(1<<k)+1]]?f[k][l]:f[k][r-(1<<k)+1];
}

struct Query{
	int op,x,sign;
};

vector<Query> v[N];

void solve(int l,int r){
	if(l>r) return;
	int mid=ask(l,r),p=(k+1)*max(a[mid]-b[mid],0ll);
	if(r-mid+1<=mid-l+1){
		for(int i=mid;i<=r;i++){
			v[mid-1].push_back({1,t[i]-p,1});
			if(l-2>=0) v[l-2].push_back({1,t[i]-p,-1});
			tmp[++tot]=t[i]-p;
		}
	}
	else{
		for(int i=l;i<=mid;i++){
			v[r].push_back({-1,t[i-1]+p,1});
			v[mid-1].push_back({-1,t[i-1]+p,-1});
			tmp[++tot]=t[i-1]+p;
		}
	}
	solve(l,mid-1);
	solve(mid+1,r);
}

signed main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i];
	init();
	for(int i=1;i<=n;i++){
		sum[i][0]=sum[i-1][0],sum[i][1]=sum[i-1][1];
		if(a[i]>b[i]) sum[i][0]+=a[i]-b[i];
		else sum[i][1]+=b[i]-a[i];
		t[i]=sum[i][0]-k*sum[i][1];
	}
	for(int i=0;i<=n;i++) tmp[++tot]=t[i];
	solve(1,n);
	sort(tmp+1,tmp+tot+1);
	T=unique(tmp+1,tmp+tot+1)-tmp-1;
	int Ans=0;
	for(int i=0;i<=n;i++){
		Add(Val(t[i]),1);
		for(auto x:v[i]){
			int val=Val(x.x);
			if(x.op==1) Ans+=x.sign*Ask(val);
			else Ans+=x.sign*(Ask(T)-Ask(val-1));
		}
	} 
	cout<<Ans;
	return 0;
}
```
