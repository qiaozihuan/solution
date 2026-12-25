首先我们考虑路径应该是先往一个方向走一段，再往另一个方向走一段，走多于 $1$ 次重复路径一定不优。

那么我们将路径分为向右走，向左走，向右走再折返，向左走再折返。

这几种路径本质上差不多，这里只以向左走为例讲解。

设计状态 $f_i$ 表示花费 $i$ 天向左走所可以参观的景点数量最大值，那么我们把过程中移动和参观的花费分开计算，假定我们走到第 $j$ 的城市，那么我们会花费 $start - j$ 的时间移动，剩下的时间则一定是参观区间 $[j,start]$ 中景点最多的 $i - start + j$ 个城市，这一个过程可以用主席树维护，而不难发现 $f_i$ 具有决策单调性，因此考虑分治优化即可在 $O(n \log^2 n)$ 的时间内解决问题。

另外本题较为卡空间，需要将 $a_i$ 离散化。

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
const int maxn = 3e5+114;
int top;
long long f[maxn],g[maxn],f1[maxn],g1[maxn];
int root[maxn];
__gnu_pbds::gp_hash_table<int,int> F,G;
int n,d; 
int a[maxn],s;
struct Node{
    int sum,ls,rs;
	long long val;
}tr[maxn*20];
int tot;
long long mx,p;
inline long long kth(int lt,int rt,int L,int R,int k){
	k=min(k,tr[R].sum-tr[L].sum);
    if(lt==rt){
    	return 1ll*k*G[lt];
	}
	if(k<1) return 0;
    int mid=(lt+rt)>>1;
    if((tr[tr[R].rs].sum-tr[tr[L].rs].sum)>=k){
        return kth(mid+1,rt,tr[L].rs,tr[R].rs,k);
    }
    else{
        return (tr[tr[R].rs].val-tr[tr[L].rs].val)+kth(lt,mid,tr[L].ls,tr[R].ls,k-(1ll*tr[tr[R].rs].sum-1ll*tr[tr[L].rs].sum));
    }
}
inline void add(int cur,int lst,int lt,int rt,long long pos){
    tr[cur].sum=tr[lst].sum+1;
    tr[cur].val=tr[lst].val+G[pos];
    if(lt==rt){
        return ;
    }
    int mid=(lt+rt)>>1;
    if(pos<=mid){
        tr[cur].rs=tr[lst].rs;
        tr[cur].ls=++tot;
        add(tr[cur].ls,tr[lst].ls,lt,mid,pos);
    }
    else{
        tr[cur].ls=tr[lst].ls;
        tr[cur].rs=++tot;
        add(tr[cur].rs,tr[lst].rs,mid+1,rt,pos);
    }
}
void solve1(int l,int r,int L,int R){
	if(l>r) return ;
	int mid=(l+r)>>1;
	mx=0,p=R;
	for(int i=L;i<=R;i++){
		if(kth(1,top,root[i-1],root[s-1],mid-(s-i))>mx){
			mx=kth(1,top,root[i-1],root[s-1],mid-(s-i));
			p=i;
		}
	}
	f[mid]=mx;
	solve1(l,mid-1,p,R);
	solve1(mid+1,r,L,p);
}
void solve2(int l,int r,int L,int R){
	if(l>r) return ;
	int mid=(l+r)>>1;
	mx=0,p=L;
	for(int i=L;i<=R;i++){
		if(kth(1,top,root[s],root[i],mid-(i-s))>mx){
			mx=kth(1,top,root[s],root[i],mid-(i-s));
			p=i;
		}
	}
	g[mid]=mx;
	solve2(l,mid-1,L,p);
	solve2(mid+1,r,p,R);
}
void solve3(int l,int r,int L,int R){
	if(l>r) return ;
	int mid=(l+r)>>1;
	mx=0,p=R;
	for(int i=L;i<=R;i++){
		if(kth(1,top,root[i-1],root[s-1],mid-(s-i)*2)>mx){
			mx=kth(1,top,root[i-1],root[s-1],mid-(s-i)*2);
			p=i;
		}
	}
	f1[mid]=mx;
	solve3(l,mid-1,p,R);
	solve3(mid+1,r,L,p);
} 
void solve4(int l,int r,int L,int R){
	if(l>r) return ;
	int mid=(l+r)>>1;
	mx=0,p=L;
	for(int i=L;i<=R;i++){
		if(kth(1,top,root[s],root[i],mid-(i-s)*2)>mx){
			mx=kth(1,top,root[s],root[i],mid-(i-s)*2);
			p=i;
		}
	}
	g1[mid]=mx;
	solve4(l,mid-1,L,p);
	solve4(mid+1,r,p,R);
}
int b[maxn];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>s>>d;
	s++;//我比较习惯标号从 1 开始
	for(int i=1;i<=n;i++){
		cin>>a[i];
		b[i]=a[i];
	}
	sort(b+1,b+n+1);
	for(int i=1;i<=n;i++){
		F[b[i]]=i;
		G[i]=b[i];
	}
	top=n+10;
	for(int i=1;i<=n;i++){
		root[i]=++tot;
		add(root[i],root[i-1],1,top,F[a[i]]);
	}
	solve1(0,d,1,s-1);
	solve2(0,d,s+1,n);
	solve3(0,d,1,s-1);
	solve4(0,d,s+1,n);
	long long ans=0;
	for(int i=0;i<=d;i++) ans=max(max(ans,g1[i]+f[d-i]),f1[i]+g[d-i]);
	for(int i=1;i<=d;i++) ans=max(max(ans,g1[i-1]+f[d-i]+a[s]),f1[i-1]+g[d-i]+a[s]);
	cout<<ans<<'\n'; 
}
```
