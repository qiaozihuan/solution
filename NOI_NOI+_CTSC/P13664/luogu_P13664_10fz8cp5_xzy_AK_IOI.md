#### 思路分析

首先有一个性质是要么只删列，要么只删行，因为你这样能让一行或列保留最多的元素，这样 $\operatorname{mex}$ 值能保证最大，那么这题就变成了数据结构题了，我们只需要把每个询问的子矩阵拆成一行一行的以及一列一列的分别维护即可。


以下设题目给的矩阵为 $T$。下面只讨论一行一行的情况，另一种同理。考虑扫描线，我们将询问离线下来，按 $y1$ 从小到大处理，从左往右依次扫过去。然后我们设现在扫到第 $k$ 列，再设 $f_{i,j}$ 为第 $i$ 行大小为 $j$ 的数第一次在第 $k$ 列后出现的列数，换个形式讲，设第 $i$ 行所有大小为 $j$ 的数所在的列数构成的数列为 $A_{i,j}$ ，则 $f_{i,j}$ 为 $A_{i,j}$ 中第一个**严格大于** $k$ 的数。


那么对于一个查询我们只需要找到最大的 $x$ 满足以下条件：

- 对于 $\forall i \in [0,x-1]$，都满足 $\forall j \in [yl,yr],f_{j,i}\le xr$

显然满足单调性，可以二分，考虑如何用 DS 维护这个东西，由于答案小于等于 $\max(n,m)+1$，所以 $f_{i,j}$ 的 $j$ 也只用维护到 $\max(n,m)+1$，考虑线段树套线段树，外层线段树维护这个区间所有 $j$ 的 $f_{i,j}(l1\le i \le r1)$ 的最大值，内层线段树则具体到每一段 $j$ 的 $f_{i,j}(l1\le i \le r1，l2 \le j \le r2)$ 的最大值。

那怎么扫描线呢？设现在扫到了第 $k$ 列，扫到了第 $p$ 行，我们找出外层线段树所对应区间包含 $k$ 的节点，将他们的内层线段树的所对应区间 $[T_{p,k},T_{p,k}]$ 的节点权值修改为 $f_{p,T_{p,k}}$ ，并在内层线段树上 $pushup$，以及更新 $f_{p,T_{p,k}}$。

差不多就写完了，查询时将区间取出来，线段树上二分即可。

设 $n\times m$ 与 $q$ 同阶，则时间复杂度为 $\mathcal{O}(q \log^2 q)$，常数极大，需强力卡常。
#### 完整代码

由于评测机波动，有时不能过。

[AC记录](https://www.luogu.com.cn/record/260736583)
```cpp
#include<bits/stdc++.h>
using namespace std;
#define lli long long
#define ull unsigned long long
#define db long double
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=3e5+10;
const int C=3e5+1;
const int M=21;
const int inf=1e9;
inline int read(){
	int x=0;
	bool flag=1;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-')
			flag=0;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		x=(x<<1)+(x<<3)+c-'0';
		c=getchar();
	}
	return (flag?x:~(x-1));
}
inline void write(int x){
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
    return;
}
bool st;
struct node{
	int ls,rs,mx,num;
}tr[N<<3];
struct ques{
	int xl,yl,xr,yr,id;
}v[N];
int L[N<<2],R[N<<2],root[N<<2];
int numa,add[N<<2];
int len[N<<2];
int a[N];
int zhi=1,mm,ii,jj,k,l;
unordered_map<int,bool>mp[N];
int ans[N];
int n,m,q,tot,pmx,b;
bool en;
inline bool cmp1(ques a,ques b){
	return a.yl<b.yl;
}
inline bool cmp2(ques a,ques b){
	return a.xl<b.xl;
}
inline void update(int &p,int l,int r,int pos,int d,int delta,int len){
	if (!p) tot++,p=tot;
	if (l==r){
		tr[p].num+=delta;
		tr[p].mx=d;
		return;
	}
	int mid=(l+r)>>1;
	if (pos<=mid) update(tr[p].ls,l,mid,pos,d,delta,len);
	else update(tr[p].rs,mid+1,r,pos,d,delta,len);
	tr[p].num=tr[tr[p].ls].num+tr[tr[p].rs].num;
	tr[p].mx=max(tr[tr[p].ls].mx,tr[tr[p].rs].mx);
}
inline int get(int p,int l,int r,int pos){
	if (!p) return inf;
	if (l==r) return tr[p].mx;
	int mid=(l+r)>>1;
	if (pos<=mid) return get(tr[p].ls,l,mid,pos);
	else return get(tr[p].rs,mid+1,r,pos);
} 
inline void build(int l,int r,int p){
	L[p]=l,R[p]=r;
	if (l==r) return;
	int mid=(l+r)>>1;
	build(l,mid,ls(p));
	build(mid+1,r,rs(p));
}
inline void updateseg(int p,int l,int pos,int d,int delta){
	if (L[p]==R[p]){
		update(root[p],0,pmx,pos,d,delta,R[p]-L[p]+1);
		return;
	}
	int mid=(L[p]+R[p])>>1;
	if (l<=mid) updateseg(ls(p),l,pos,d,delta);
	else updateseg(rs(p),l,pos,d,delta);
	int a=get(root[ls(p)],0,pmx,pos);
	if (a==inf){
		update(root[p],0,pmx,pos,inf,delta,R[p]-L[p]+1);
		return;
	}
	int b=get(root[rs(p)],0,pmx,pos);
	update(root[p],0,pmx,pos,max(a,b),delta,R[p]-L[p]+1);
}
inline int querykth(int l,int r,int k){
	if (l==r) return l;
	int mid=(l+r)>>1;
	int mx=-1;
	F(i,1,numa){
		if (!tr[add[i]].ls){
			mx=inf;
			break;
		} 
		if (tr[tr[add[i]].ls].num!=len[i]*(mid-l+1)){
			mx=inf;
			break;
		}
		mx=max(mx,tr[tr[add[i]].ls].mx);
	}
	if (k<mx){
		F(i,1,numa) add[i]=tr[add[i]].ls;
		return querykth(l,mid,k);
	} 
	else{
		F(i,1,numa) add[i]=tr[add[i]].rs;
		return querykth(mid+1,r,k);
	}
}
inline void getseg(int p,int l,int r){
	if (l<=L[p] && R[p]<=r){
		numa++;
		add[numa]=root[p];
		len[numa]=R[p]-L[p]+1;
		return;
	}
	int mid=(L[p]+R[p])>>1;
	if (l<=mid) getseg(ls(p),l,r);
	if (mid+1<=r) getseg(rs(p),l,r);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	n=read();m=read();q=read();
	pmx=m;
	vector<int>vec[max(n,m)+1];
	F(i,1,n){
		F(j,1,m) b=read(),a[(i-1)*m+j]=b;
	}
	F(i,1,q){
		v[i].xl=read();
		v[i].yl=read();
		v[i].xr=read();
		v[i].yr=read();
		//cin>>v[i].xl>>v[i].yl>>v[i].xr>>v[i].yr;
		v[i].id=i;
	}
	build(1,n,1);
	sort(v+1,v+1+q,cmp1);
	R(i,m,1){
		F(j,1,n){
			if (a[(j-1)*m+i]<=pmx){
				int delta=mp[j][a[(j-1)*m+i]];
				delta=1-delta;
				updateseg(1,j,a[(j-1)*m+i],i,delta);
				mp[j][a[(j-1)*m+i]]=1;
			}
		}
	}
	F(i,1,n) F(j,1,m) if (a[(i-1)*m+j]<=pmx) vec[a[(i-1)*m+j]].pu((i-1)*m+j);
	F(i,1,m){
		while (zhi<=q && v[zhi].yl==i){
			numa=0;
			getseg(1,v[zhi].xl,v[zhi].xr);
			ans[v[zhi].id]=max(ans[v[zhi].id],querykth(0,pmx,v[zhi].yr));
			zhi++;
		}
		if (zhi>q) break;
		F(j,1,n){
			if (a[(j-1)*m+i]<=pmx){
				k=(j-1)*m+i;
				l=lower_bound(vec[a[(j-1)*m+i]].begin(),vec[a[(j-1)*m+i]].end(),k)-vec[a[(j-1)*m+i]].begin();
				if (l==(int)vec[a[(j-1)*m+i]].size()-1){
					updateseg(1,j,a[(j-1)*m+i],inf,0);
				}
				else{
					mm=vec[a[(j-1)*m+i]][l+1];
					ii=mm/m+1,jj=mm%m;
					if (!jj) jj=m,ii--;
					if (ii!=j) updateseg(1,j,a[(j-1)*m+i],inf,0);
					else updateseg(1,j,a[(j-1)*m+i],jj,0);
				}
			}
		}
	}
	F(i,1,tot) tr[i].ls=tr[i].rs=tr[i].mx=tr[i].num=0;
	tot=0;
	pmx=n;
	build(1,m,1);
	F(i,1,m*4) root[i]=0;
	sort(v+1,v+1+q,cmp2);
	F(i,1,n) mp[i].clear();
	F(i,0,pmx) vec[i].clear();
	R(i,n,1){
		F(j,1,m){
			if (a[(i-1)*m+j]<=pmx){
				int delta=mp[j][a[(i-1)*m+j]];
				delta=1-delta;
				updateseg(1,j,a[(i-1)*m+j],i,delta);
				mp[j][a[(i-1)*m+j]]=1;
			}
		}
	}
	F(i,1,m) F(j,1,n) if (a[(j-1)*m+i]<=pmx) vec[a[(j-1)*m+i]].pu((i-1)*n+j);
	zhi=1;
	F(i,1,n){
		while (zhi<=q && v[zhi].xl==i){
			numa=0;
			getseg(1,v[zhi].yl,v[zhi].yr);
			ans[v[zhi].id]=max(ans[v[zhi].id],querykth(0,pmx,v[zhi].xr));
			zhi++;
		}
		if (zhi>q) break;
		F(j,1,m){
			if (a[(i-1)*m+j]<=pmx){
				k=(j-1)*n+i;
				l=lower_bound(vec[a[(i-1)*m+j]].begin(),vec[a[(i-1)*m+j]].end(),k)-vec[a[(i-1)*m+j]].begin();
				if (l==(int)vec[a[(i-1)*m+j]].size()-1){
					updateseg(1,j,a[(i-1)*m+j],inf,0);
				}
				else{
					mm=vec[a[(i-1)*m+j]][l+1];
					ii=mm/n+1,jj=mm%n;
					if (!jj) jj=n,ii--;
					if (j!=ii) updateseg(1,j,a[(i-1)*m+j],inf,0);
					else updateseg(1,j,a[(i-1)*m+j],jj,0);
				}
			}
		}
	}
	F(i,1,q) write(ans[i]),putchar('\n');
	return 0;
}
```
