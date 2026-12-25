# 前言

考试题，写过这题题解的没有通过。这里使用 zkw 线段树卡常，最优解第一。

# 正文

问题实际上是要求我们维护一个长度为 $K$ 的序列滑动窗口的最大值，我们考虑使用单调队列预处理出所有长度为 $K$ 的块的信息，比如端点 $i$，我们钦定 $a_i$ 是最大值，然后找一下 $[i+1,i+K-1]$ 和 $[i-K+1,i-1]$ 的区间最大值以及**其位置**更新答案，我们记录这个值为 $f_i$。

此时我们找到了一对 $pre_i$ 和 $lst_i$ 分别表示端点 $i$ 在 $[i-K+1,i-1]$ 和 $[i+1,i+K-1]$ 区间最大值的位置，我们实际上只需要在意其前驱后继的贡献即可，证明通过反证易得。

换句话说，我们每次修改只需要在意 $O(1)$ 个点对，这是好做的，使用线段树维护一下最大值和位置即可，支持强制在线，时间复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+5;
int n,K,m,q[N],a[N],head,tail,f[N],pre[N],lst[N],op;
struct tree{
	int id,val;
}c[N<<2];
int calc(int x,int y){
	return (a[x]>a[y]?x:y);
}
	int M=1;
	void build(){
		while(M<=n+1)M<<=1;
		for(int i = 1;i <= n;i++){
			c[i+M].id=i;
			if(a[i]>=a[pre[i]]&&a[i]>a[lst[i]])c[i+M].val=f[i];
			else c[i+M].val=0;
		}
		for(int i = M;i >= 1;i--){
			c[i].val=max(c[i<<1].val,c[i<<1|1].val);
			c[i].id=calc(c[i<<1].id,c[i<<1|1].id);
		}
	}
	void addid(int x){
		c[x+M].id=x;
		for(int i = (x+M)/2;i >= 1;i>>=1)c[i].id=calc(c[i<<1].id,c[i<<1|1].id);
	}
	void xg(int x,int k){
		c[x+M].val=k;
		for(int i = (x+M)/2;i >= 1;i>>=1)c[i].val=max(c[i<<1].val,c[i<<1|1].val);
	}
	int query(int l,int r){
		if(l>r)return 0;
		int ans1=0,ans2=0;
		for(l = l+M-1,r=r+M+1;l^r^1;l>>=1,r>>=1){
		//	cout << "fuck" << l << " " << r << "\n";
			if(!(l&1))ans1=calc(ans1,c[l^1].id);
			if(r&1)ans2=calc(c[r^1].id,ans2);
		}return calc(ans1,ans2);
	}
void insert(int id){
	int pre1=query(max(1ll,id-K),id-1),lst1=query(id+1,min(id+K,n));
	if(a[id]>=a[pre1]&&a[id]>a[lst1])xg(id,a[id]+max(a[pre1],a[lst1]));
}
signed main(){
	//freopen("sequence5.in","r",stdin);
	//freopen("answer.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n >> K >> m;K--;
	for(int i = 1;i <= n;i++)cin >> a[i];
	q[head=tail=1]=1;
	for(int i = 2;i<= n;i++){
		while(head<=tail&&q[head]<i-K)head++;
		f[i]=a[i]+a[pre[i]=q[head]];
		while(head<=tail&&a[i]>=a[q[tail]])tail--;q[++tail]=i;
	}q[head=tail=1]=n;
	for(int i = n-1;i >= 1;i--){
		while(head<=tail&&q[head]>i+K)head++;
		f[i]=max(f[i],a[i]+a[lst[i]=q[head]]);
		while(head<=tail&&a[i]>a[q[tail]])tail--;q[++tail]=i;
	}build();int lastans=c[1].val;
	cout << c[1].val << "\n";
	for(int i = 1,x,k;i <= m;i++){
		cin >> x >> k;
		a[x]=k;addid(x);
		int pr = query(max(1ll,x-K),x-1),ls = query(x+1,min(x+K,n));
		if(a[x]>=a[pr]&&a[x]>a[ls]){
			xg(x,a[x]+max(a[pr],a[ls]));
		}else{
			xg(x,0);
			if(pr)insert(pr);
			if(ls)insert(ls);
		}cout << (lastans=c[1].val) << "\n";
	}
	return 0;
}//by wyt

```
