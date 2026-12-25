## 分析

考虑 dp，$f_i$ 表示击杀前 $i$ 只怪兽，所能剩下的最多硬币数。

若一把攻击力为 $t$ 的剑要杀死 $[l,r]$ 区间的所有怪兽要满足，令 $H(l,r)=\max\limits_{j=l}^r h_j$：

1. $r-l+1\le k$。

2. $t\ge H(l,r)$。

也就是贪心的想，要想杀死 $[l,r]$ 区间的所有怪兽，会选择 $t\ge H(l,r)$ 的价格最小的剑。

定义 $g(H)=\min\limits_{i\in[1,m]\land s_i\ge H(l,r)} c_i$，即为价格最小的剑的价值。

定义 $pr_i=\sum\limits_{j=1}^i r_j$。

转移如下：

$$f_i=pr_i+\max_{j=i-k}^{i-1} [f_j\ge g(H(j+1,i))]f_j-pr_j-g(H(j+1,i))$$

$H$ 函数可以 $st$ 表预处理，$g$ 函数可以二分 $\log_2$ 的复杂度求，转移 $O(n^2\log_2 n)$（可能有更优秀复杂度的暴力），考虑优化。

考虑线段树优化，节点维护限制条件 $lim=\min f_j-g(H(j+1,i))$，和转移贡献 $mx=\max f_j-pr_j-g(H(j+1,i))$。

对于 $g(H(j+1,i))$，若当前处理的怪兽 $i$ 加入改变了 $H(j+1,i)$，在线段树上做区间加修改 $g$ 变化量（以上过程单调栈维护），对于修改后 $lim<0$ 的，将其 $mx$ 修改成极小，$lim$ 改成极大表示不再考虑。

均摊复杂度 $O(n\log n)$。

## $Code$

```cpp
#include<bits/stdc++.h> 
using namespace std;
#define int long long
using pii=pair<int,int>;
const int N=5e5+5;
pii z[N];
int n,m,k,x,pr[N],st[25][N],val[N],f[N];
void init(){
	for(int i=1;i<=__lg(n);i++){
		for(int j=1;j+(1<<i)-1<=n;j++){
//			cerr<<"ok";
			st[i][j]=max(st[i-1][j],st[i-1][j+(1<<(i-1))]);
		}
	}
} 
int H(int l,int r){
	int k=__lg(r-l+1);
	return max(st[k][l],st[k][r-(1<<k)+1]);
}
int g(int x){
	int te=lower_bound(z+1,z+m+1,make_pair(x,0ll))-z;
	if(te==m+1){
		cout<<"No";
		exit(0);
	}
	return val[te];
}
struct pio{
	#define ls x*2
	#define rs x*2+1
	#define mid (l+r)/2
	int mx[N<<2],lim[N<<2],la[N<<2];
	void up(int x){
		mx[x]=max(mx[ls],mx[rs]);
		lim[x]=min(lim[ls],lim[rs]);
	}	
	void push(int x,int k){
		mx[x]+=k,lim[x]+=k;
		la[x]+=k;
	}
	void down(int x){
		push(ls,la[x]),push(rs,la[x]),la[x]=0;
	}
	void build(int x,int l,int r){
		mx[x]=-1e18;
		lim[x]=1e18;
		if(l==r)return ;
		build(ls,l,mid),build(rs,mid+1,r);
	}
	void del(int x,int l,int r){
		if(lim[x]>=0)return ;
		if(l==r){
			mx[x]=-1e18;
			lim[x]=1e18;
			return ;
		}
		down(x);
		del(ls,l,mid),del(rs,mid+1,r);
		up(x);
	}
	void modify(int x,int l,int r,int l1,int r1,int k){
		if(l>r1||r<l1)return ;
		if(l>=l1&&r<=r1){
			push(x,k);
			return ;
		}
		down(x);
		modify(ls,l,mid,l1,r1,k),modify(rs,mid+1,r,l1,r1,k);
		up(x); 
	}
	int query(int x,int l,int r,int l1,int r1){
		if(l>r1||r<l1)return -1e18;
		if(l>=l1&&r<=r1)return mx[x];
		down(x);
		return max(query(ls,l,mid,l1,r1),query(rs,mid+1,r,l1,r1));
	}
	void modify2(int x,int l,int r,int l1,int r1,int k,int p){
		if(l>r1||r<l1)return ;
		if(l>=l1&&r<=r1){
			lim[x]=k;
			mx[x]=p;
			return ;
		}
		down(x);
		modify2(ls,l,mid,l1,r1,k,p),modify2(rs,mid+1,r,l1,r1,k,p);
		up(x); 
	}
	#undef mid
}tr;
int s[N],p[N],top;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m>>k>>x;
	for(int i=1;i<=n;i++){
		cin>>st[0][i]>>pr[i];
		pr[i]+=pr[i-1];
	}
    for(int i=1;i<=m;i++){
    	cin>>z[i].first>>z[i].second;
	}
	init();
	sort(z+1,z+m+1);
	val[m+1]=1e9;
	tr.build(1,0,n);
	tr.modify2(1,0,n,0,0,x,x);
	for(int i=m;i>=0;i--)val[i]=min(val[i+1],z[i].second);
	f[0]=x;
	for(int i=1;i<=n;i++){
		int now=i-1;		
		tr.modify(1,0,n,i-1,i-1,-g(st[0][i]));
		while(top&&p[top]<st[0][i]){
			tr.modify(1,0,n,s[top],now-1,g(p[top])-g(st[0][i]));
			now=s[top];
			top--;
		}
		tr.del(1,0,n);
		s[++top]=now;
		p[top]=st[0][i];
		f[i]=tr.query(1,0,n,max(i-k,0ll),i-1)+pr[i];
		tr.modify2(1,0,n,i,i,f[i],f[i]-pr[i]);
	}
	cout<<(f[n]>=0?"Yes":"No");
	return 0;
}
```
