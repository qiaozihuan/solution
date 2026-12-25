问题等价于 $\max-\min=r-l$。

考虑扫描线维护。

定 $r$。

定义 $t=\max-\min+l-r$。

初始 $t$ 全部都是 $0$。

显然 $t=0$ 时才会对答案造成贡献。

注意到序列是排列，原序列中的数互不相同，故 $t\ge0$。

那么就转化成了最小值计数问题，用线段树维护即可。

还剩下一个问题：怎么维护 $t$。

考虑 $r\gets r+1$ 会带来什么影响。

首先 $[1,r-1]$ 的 $t$ 因为 $r+1$ 都会 $-1$。

然后看这个 $\max$ 和 $\min$。

首先如果 $\max,\min$ 不是 $P_r$，就没影响。

否则以最小值为例，令 $pos_r$ 表示 $P_r$ 作为最小值覆盖到的左端点，找到 $POS$ 为 $[pos_r,r-1]$ 最小值对应的位置。

然后更新 $[pos_r,POS]$，再找 $[POS+1,r-1]$，以此类推，直到 $POS=r-1$ 结束。

注意每个值只会加入一次，删除一次，所以总时间复杂度为 $O(n\log n)$。

最大最小随便搞个 ST 表就是了。

扫描线也是 $O(n\log n)$。

综上，时间 $O(n\log n)$，空间 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ls p<<1
#define rs p<<1|1
using namespace std;
const int N=5e4+5;
int n,a[N],t[N<<2],cnt[N<<2],tag[N<<2],pos_max[N],pos_min[N],st_min[N][20],st_max[N][20],Log[N],ans;
stack<int> s;
inline int mymax(int p,int q){ return a[p]>a[q]?p:q; }
inline int mymin(int p,int q){ return a[p]<a[q]?p:q; }
inline int qmax(int l,int r){
	int k=Log[r-l+1];
	return mymax(st_max[l][k],st_max[r-(1<<k)+1][k]);
}
inline int qmin(int l,int r){
	int k=Log[r-l+1];
	return mymin(st_min[l][k],st_min[r-(1<<k)+1][k]);
}
void build(int p,int l,int r){
	tag[p]=0,t[p]=0,cnt[p]=r-l+1;
	if(l==r) return;
	int mid=l+r>>1;
	build(ls,l,mid),build(rs,mid+1,r);
}
inline void pushup(int p){
	t[p]=min(t[ls],t[rs]);
	cnt[p]=(t[ls]==t[p])*cnt[ls]+(t[rs]==t[p])*cnt[rs];
}
inline void pushdown(int p){
	t[ls]+=tag[p],tag[ls]+=tag[p];
	t[rs]+=tag[p],tag[rs]+=tag[p];
	tag[p]=0;
}
void update(int p,int l,int r,int ql,int qr,int v){
	if(ql<=l&&r<=qr){
		t[p]+=v,tag[p]+=v;
		return;
	}
	pushdown(p);
	int mid=l+r>>1;
	if(ql<=mid) update(ls,l,mid,ql,qr,v);
	if(mid<qr) update(rs,mid+1,r,ql,qr,v);
	pushup(p);
}
int query(int p,int l,int r,int ql,int qr){
	if(ql<=l&&r<=qr) return (t[p]==0)*cnt[p];
	pushdown(p);
	int mid=l+r>>1,res=0;
	if(ql<=mid) res+=query(ls,l,mid,ql,qr);
	if(mid<qr) res+=query(rs,mid+1,r,ql,qr);
	return res;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1,x,y;i<=n;++i) cin>>a[i];
	build(1,1,n);
	for(int i=n;i;--i){
		while(s.size()&&a[s.top()]>a[i]) pos_min[s.top()]=i+1,s.pop();
		s.push(i);
	}
	while(s.size()) pos_min[s.top()]=1,s.pop();
	for(int i=n;i;--i){
		while(s.size()&&a[s.top()]<a[i]) pos_max[s.top()]=i+1,s.pop();
		s.push(i);
	}
	while(s.size()) pos_max[s.top()]=1,s.pop();
	for(int i=1;i<=n;++i) st_max[i][0]=st_min[i][0]=i;
	for(int i=2;i<=n;++i) Log[i]=Log[i>>1]+1;
	for(int j=1;j<=Log[n];++j) for(int i=1;i+(1<<j)-1<=n;++i){
		st_max[i][j]=mymax(st_max[i][j-1],st_max[i+(1<<j-1)][j-1]);
		st_min[i][j]=mymin(st_min[i][j-1],st_min[i+(1<<j-1)][j-1]);
	}
	for(int r=1;r<=n;++r){
		if(r!=1) update(1,1,n,1,r-1,-1);		
		int pos=pos_max[r];
		while(pos<r){
			int p=qmax(pos,r-1);
			update(1,1,n,pos,p,a[r]-a[p]);
			pos=p+1;
		}
		pos=pos_min[r];
		while(pos<r){
			int p=qmin(pos,r-1);
			update(1,1,n,pos,p,a[p]-a[r]);
			pos=p+1;
		}
		ans+=query(1,1,n,1,r);
	}
	cout<<ans<<endl;
	return 0;
} 
```
