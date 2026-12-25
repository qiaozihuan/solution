考虑限制 $i$ 规定了什么：

1. $\forall j\in[l_i,r_i],a_j\le x_i$。
2. $\exist j\in[l_i,r_i],a_j=x_i$。

第一个限制是很好处理的。差分一下之后用扫描线扫过去、堆维护即可。设 $a_i$ 的上界为 $v_i$。

对于第二个限制，先将没有限制的 $a_i$ 去掉（答案 $\times h$），然后将 $v_i$ 相同的 $i$ 放在一起处理。对于限制 $l_i,r_i,v_i$，若这个区间内没有 $v_i$ 则无解，否则设 $L$ 为最小的 $l_i\le L\le r_i,v_L=x_i$，$R$ 为最大的，则原条件等价于 $L$ 到 $R$ 之间至少有一个 $v_i$。令 $lim_R$ 为上述限制中最小的 $L$（若不存在则为 $-1$）。

于是，原问题转化成了下面的一个问题：

> 求序列 $a$ 的个数，使得 $0\le a_i\le v$，且 $\forall lim_i\neq-1,\exist j\in[lim_i,r_i],a_j=v_i$。

考虑 $dp$。设 $dp_i$ 表示到第 $i$ 位的答案，$f_{i,j}$ 表示到第 $i$ 位，上一个 $v$ 是在位置 $j$ 的方案数，则有
$$
dp_i=\sum f_{i,j}\\
f_{i,i}=dp_{i-1}+s\\
f_{i,j}=f_{i-1,j}\times v,j\ge lim_i\\
f_{i,j}=0,j<lim_i
$$
其中 $v$ 表示前面还没有 $v$ 的方案数。

发现转移只涉及区间乘、区间取 $0$（区间乘 $0$）和区间和，用线段树维护即可。

时间复杂度 $O(n\log n)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5,mod=1e9+7;
int n,m,h,l[N],r[N],v[N],ans=1;
vector<int>p[N],lim[N];
vector<pair<int,bool>>c[N];
int sum[N<<2],tag[N<<2];
void maketag(int k,int x){sum[k]=sum[k]*x%mod,tag[k]=tag[k]*x%mod;}
void pushdown(int k,int ls,int rs){maketag(ls,tag[k]),maketag(rs,tag[k]),tag[k]=1;}
void pushup(int k,int ls,int rs){sum[k]=(sum[ls]+sum[rs])%mod;}
void build(int k,int L,int R){
	tag[k]=1;
	if(L==R){sum[k]=1;return ;}
	int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
	build(ls,L,mid),build(rs,mid+1,R);
	pushup(k,ls,rs);
}
void update(int k,int L,int R,int l,int r,int x){
	if(L>r||R<l) return ;
	if(l<=L&&R<=r){maketag(k,x);return ;}
	int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
	pushdown(k,ls,rs);
	update(ls,L,mid,l,r,x),update(rs,mid+1,R,l,r,x);
	pushup(k,ls,rs);
}
int query(){return sum[1];}
void init(){
	for(int i=1;i<=m;i++)
		c[l[i]].push_back(make_pair(v[i],1)),
		c[r[i]+1].push_back(make_pair(v[i],0));
	priority_queue<int,vector<int>,greater<int>>add,del;
	for(int i=1;i<=n;i++){
		for(auto j:c[i])
			if(j.second) add.push(j.first);
			else del.push(j.first);
		while(!del.empty()&&add.top()==del.top()) add.pop(),del.pop();
		if(add.empty()) ans=ans*h%mod;
		else p[add.top()].push_back(i);
	}
	for(int i=0;i<h;i++) lim[i].resize(p[i].size(),-1);
	for(int i=1;i<=m;i++){
		vector<int>&vec=p[v[i]];
		int L=lower_bound(vec.begin(),vec.end(),l[i])-vec.begin(),R=upper_bound(vec.begin(),vec.end(),r[i])-vec.begin()-1;
		if(L>R){cout<<"0\n";exit(0);}
		lim[v[i]][R]=max(lim[v[i]][R],L);
	}
}
void solve(){
	for(int i=0;i<h;i++){
		int n=p[i].size(),dp=0,add=1;
		if(!n) continue ;
		build(1,0,n-1);
		for(int j=0;j<n;j++){
			update(1,0,n-1,0,j-1,i);
			update(1,0,n-1,j,j,(dp+add)%mod);
			if(~lim[i][j]) update(1,0,n-1,0,lim[i][j]-1,0);
			dp=(query()-(n-j-1)+mod)%mod;
            if(lim[i][j]<0) add=add*i%mod;
            else add=0;
        }
		ans=ans*dp%mod;
	}
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
	cin>>n>>m>>h;
	for(int i=1;i<=m;i++) cin>>l[i]>>r[i]>>v[i];
	init(),solve();
	cout<<ans<<'\n';
    return 0;
}/*
*/
```
:::
