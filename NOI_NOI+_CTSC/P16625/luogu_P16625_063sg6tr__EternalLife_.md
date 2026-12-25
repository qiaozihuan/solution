首先，将题目转化成求第 $k$ 大的 $(prea_r-prea_{l-1})\times(preb_r-preb_{l-1})$。

那么，本题就转化成了两个子问题。

> 1. 给定一个长度为 $n$ 的序列 $a$，$a_i$ 为整数，求前 $k$ 大/小的子段和。
> 2. 给定两个长度为 $n$ 的序列 $a,b$，$a_i,b_i$ 均为整数，求第 $k$ 大的 $a_i\times b_j$。

## 子问题 1
即求前 $k$ 大/小 的 $pre_r-pre_{l-1}$。解决前 $k$ 大即可，前 $k$ 小同理。

我们先对于每一个 $r$，用 st 表在区间 $[0,r-1]$ 中找出一个 $l$，使得 $pre_r-pre_l$ 最大，然后扔进大根堆里。此时的堆顶即最大。

那如何找次大呢，由于此时堆顶对应的 $r$ 的 $l$ 已经是最优，所以次大的左端点一定在区间 $[0,l-1]$ 和 $[l+1,r-1]$ 中，所以再用 st 表分别在区间 $[0,l-1]$ 和 $[l+1,r-1]$ 找，使得 $pre_r-pre_l$ 最大，再扔进大根堆里，一直这样操作至多 $k$ 次，弹出堆顶的 $k$ 个数即前 $k$ 大，正确性显然。

由于每次弹出一个数，压入两个数，至多 $k$ 次，故时间复杂度 $O((n+k)\log n)$。

注意：如果 $n$ 较小，前 $k$ 大和前 $k$ 小有重叠，会影响后面子问题 2 的解决，此时暴力处理即可。
## 子问题 2
考虑二分一个 $x$，然后找有多少个乘积 $\geq x$，如果个数 $\geq k$，则 $x$ 可以更大，否则减小。

找出乘积 $\geq x$ 的个数是简单的。我们先将 $a,b$ 升序排序，枚举 $a_i$，二分查找 $b_i$，使得 $a_i\times b_i\geq x$。如果 $a_i<0$，则找最小的 $b_i$，否则找最大的 $b_i$，统计即可。

时间复杂度 $O(n\log n\log V)$。
:::success[Code]
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=1e5+10;
const int len=20;
struct node1{
	int val,r;
	int ql,qr;
	bool operator<(const node1& other)const{
		return val<other.val;
	}
};
struct node2{
	int val,r;
	int ql,qr;
	bool operator<(const node2& other)const{
		return val>other.val;
	}
};
int pre[maxn];
int st[maxn][len],lg[maxn];
int cmp1(int i,int j){
	if(pre[i]<=pre[j]) return i;
	return j;
}
int cmp2(int i,int j){
	if(pre[i]>=pre[j]) return i;
	return j;
}
int query1(int l,int r){
	int k=lg[r-l+1];
	return cmp1(st[l][k],st[r-(1<<k)+1][k]);
}
int query2(int l,int r){
	int k=lg[r-l+1];
	return cmp2(st[l][k],st[r-(1<<k)+1][k]);
}
vector<int> ka,kb;
void solve1(int n,int k,int a[],vector<int>& res){
	priority_queue<node1> pq;
	st[0][0]=0;
	for(int i=1;i<=n;i++) pre[i]=pre[i-1]+a[i],st[i][0]=i;
	for(int j=1;j<len;j++){
		for(int i=0;i+(1<<j)-1<=n;i++){
			st[i][j]=cmp1(st[i][j-1],st[i+(1<<(j-1))][j-1]);
		}
	}
	for(int r=1;r<=n;r++){
		int p=query1(0,r-1);
		pq.push({pre[r]-pre[p],r,0,r-1});
	}
	while(k--&&!pq.empty()){
		node1 top=pq.top(); pq.pop();
		res.push_back(top.val);
		int r=top.r,p=query1(top.ql,top.qr);
		if(top.ql<=p-1){
			int l=query1(top.ql,p-1);
			pq.push({pre[r]-pre[l],r,top.ql,p-1});
		}
		if(p+1<=top.qr){
			int l=query1(p+1,top.qr);
			pq.push({pre[r]-pre[l],r,p+1,top.qr});
		}
	}
}
void solve2(int n,int k,int a[],vector<int>& res){
	priority_queue<node2> pq;
	st[0][0]=0;
	for(int i=1;i<=n;i++) pre[i]=pre[i-1]+a[i],st[i][0]=i;
	for(int j=1;j<len;j++){
		for(int i=0;i+(1<<j)-1<=n;i++){
			st[i][j]=cmp2(st[i][j-1],st[i+(1<<(j-1))][j-1]);
		}
	}
	for(int r=1;r<=n;r++){
		int p=query2(0,r-1);
		pq.push({pre[r]-pre[p],r,0,r-1});
	}
	while(k--&&!pq.empty()){
		node2 top=pq.top(); pq.pop();
		res.push_back(top.val);
		int r=top.r,p=query2(top.ql,top.qr);
		if(top.ql<=p-1){
			int l=query2(top.ql,p-1);
			pq.push({pre[r]-pre[l],r,top.ql,p-1});
		}
		if(p+1<=top.qr){
			int l=query2(p+1,top.qr);
			pq.push({pre[r]-pre[l],r,p+1,top.qr});
		}
	}
}
int count(int x,int k){
	int n=ka.size(),cnt=0;
	for(int v:ka){
		if(!v){
			if(x<=0) cnt+=n;
		}
		else if(v>0){
			int l=0,r=n-1,ans=n;
			while(l<=r){
				int mid=(l+r)/2;
				if(v*kb[mid]>=x) r=mid-1,ans=mid;
				else l=mid+1;
			}
			cnt+=n-ans;
		}
		else{
			int l=0,r=n-1,ans=-1;
			while(l<=r){
				int mid=(l+r)/2;
				if(v*kb[mid]>=x) l=mid+1,ans=mid;
				else r=mid-1;
			}
			cnt+=ans+1;
		}
		if(cnt>=k) return cnt;
	}
	return cnt;
}
int kth(int k){
	int n=ka.size();
	int l=min({ka[0]*kb[0],ka[0]*kb[n-1],ka[n-1]*kb[0],ka[n-1]*kb[n-1]})-1;
	int r=max({ka[0]*kb[0],ka[0]*kb[n-1],ka[n-1]*kb[0],ka[n-1]*kb[n-1]})+1;
	int ans;
	while(l<=r){
		int mid=(l+r)/2;
		if(count(mid,k)>=k) l=mid+1,ans=mid;
		else r=mid-1;
	}
	return ans;
}
int n,k,A1,B1,C,D,E1,E2,F;
int x[maxn],y[maxn],a[maxn],b[maxn],r[maxn],s[maxn];
struct pi{
	int a,b;
};
bool cp(pi x,pi y){
	if(x.a!=y.a) return x.a<y.a;
	return x.b<y.b;
}
struct qnode{
	int w;
	int x,y;
	bool operator<(const qnode& other)const{
        return w<other.w;
    }
};
int prea[maxn],preb[maxn];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int T,cnt=1;
	cin>>T;
	while(T--){
		cout<<"Case #"<<cnt<<": "; cnt++;
		cin>>n>>k>>A1>>B1>>C>>D>>E1>>E2>>F;
		x[1]=A1; y[1]=B1; r[1]=s[1]=0;
		for(int i=2;i<=n;i++){
			x[i]=(C*x[i-1]+D*y[i-1]+E1)%F;
			y[i]=(D*x[i-1]+C*y[i-1]+E2)%F;
			r[i]=(C*r[i-1]+D*s[i-1]+E1)%2;
			s[i]=(D*r[i-1]+C*s[i-1]+E2)%2;
		}
		for(int i=1;i<=n;i++){
			if(r[i]&1) a[i]=-x[i];
			else a[i]=x[i];
			if(s[i]&1) b[i]=-y[i];
			else b[i]=y[i];
		}
		if(n<=1000){
			for(int i=1;i<=n;i++) prea[i]=prea[i-1]+a[i],preb[i]=preb[i-1]+b[i];
			for(int i=1;i<=n;i++){
				for(int j=i;j<=n;j++){
					ka.push_back(prea[j]-prea[i-1]);
					kb.push_back(preb[j]-preb[i-1]);
				}
			}
			priority_queue<qnode> pq;
			sort(kb.begin(),kb.end(),greater<>());
			for(int i=0;i<ka.size();i++){
				if(ka[i]>=0) pq.push({ka[i]*kb[0],i,0});
				else pq.push({ka[i]*kb.back(),i,(int)kb.size()-1});
			}
			for(int i=1;i<=k;i++){
				qnode top=pq.top(); pq.pop();
				if(i==k) cout<<top.w<<endl;
				if(ka[top.x]>=0){
					if(top.y<kb.size()-1) pq.push({ka[top.x]*kb[top.y+1],top.x,top.y+1});
				}
				else{
					if(top.y) pq.push({ka[top.x]*kb[top.y-1],top.x,top.y-1});
				}
			}
		}
		else{
			lg[1]=0;
			for(int i=2;i<=n+1;i++) lg[i]=lg[i/2]+1;
			solve1(n,k,a,ka); solve1(n,k,b,kb);
			solve2(n,k,a,ka); solve2(n,k,b,kb);
			sort(ka.begin(),ka.end()); sort(kb.begin(),kb.end());
			cout<<kth(k)<<endl;
		}
		ka.clear(); kb.clear();
	}
	return 0;
}
```
:::
