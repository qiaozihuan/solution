根号做法，另一篇是根号分治，我的做法是直接分块。

考虑一个区间，若 $k$ 合法，我们可以合并的方式构造 $1\sim k-1$。故我们转化为找最大 $k$。

注意到区间 mex 为 $x$，分段后一定有一个位置不超过 $x$。所以我们假设每一段的 mex 为 $t$，有 $t\le x$。因为区间存在其它值，故 $t\ge x$，所以说 $t=x$。

考虑求最大 $k$，显然，我们可以考虑从左到右枚举，每次 $1\sim t-1$ 集齐就清空，判断一下边界，根据清空次数算答案。

也就是题目分为两部分，一部分是区间 mex，另一部分是优化后面的操作。

---

区间 mex 我想了挺久，这里有个比较简单的做法。考虑离线扫描线，扫到 $r$ 的时候维护 $f_i$ 表示 $i$ 最后一次出现的位置。我们只需要找到第一个 $f_i$ 使 $f_i<l$ 即可。

时间复杂度 $\mathcal O(N\log V)$。

---

第二部分，考虑维护出 $nxt_i$ 表示从 $i$ 开始集齐需要跳到哪里才能够集齐 $1\sim t-1$，这里扫一下值域，也就是我们需要更新 $nxt$ 和跳。

注意到 $nxt$ 单调，我们考虑对于 $v$ 的位置找出来，对于 $a_i=v$ 找到上一个 $a_j=v$，在 $j+1\sim i$ 里面更新。这样就是一个前缀，我们二分即可。

那就是区间修改加维护跳跃，这里 $\sqrt N\log N$ 可以直接根号分治加倍增。

考虑单点修改，发现是弹飞绵羊。我们用类似的方法，对于整块，我们直接打 tag 就好了。时间复杂度是 $\mathcal O(N\sqrt N)$ 的。

---

考场边界写错了，挂成 14pts，大家正赛一定要检查一遍代码！

```c++
#include<bits/stdc++.h>
using namespace std;

namespace Firefly{
	
	const int N=6e5+10;
 	const int B=1010; 
	int nxt[N],f[N],cntf[N],belong[N],bl[B],br[B];
	int tag[N];
	
	int n,q,bsize;
	vector<int>pos[N];
	struct node{
		int l,r;
	}e[N];
	vector<pair<int,int>>vec[N];
	vector<int>qry[N];
	int a[N];
	int ans[N];
	int Mex[N];
	
	namespace Segment{
		#define ls (k<<1)
		#define rs (k<<1|1)
		#define mid ((l+r)>>1)
		int minseg[N<<2];
		void pushup(int k){
			minseg[k]=min(minseg[ls],minseg[rs]);
		}
		void change(int k,int l,int r,int x,int y){
			if(l>x||r<x)return;
			if(l==r)return minseg[k]=y,void();
			change(ls,l,mid,x,y);
			change(rs,mid+1,r,x,y);
			pushup(k);
		}
		int querymex(int k,int l,int r,int x){
			if(l==r)return l;
			if(minseg[ls]<x)return querymex(ls,l,mid,x);
			return querymex(rs,mid+1,r,x);
		}
		#undef ls
		#undef rs
		#undef mid
	}using namespace Segment;
	
	void solveMex(){
		for(int i=1;i<=q;i++)vec[e[i].r].push_back({e[i].l,i});
		for(int i=1;i<=n;i++){
			change(1,1,400010,a[i],i);
			for(auto tmp:vec[i])Mex[tmp.second]=querymex(1,1,400010,tmp.first);
		}
	}
	
	void rebuild(int b,int l,int r,int v){
		int L=bl[b],R=br[b];
		if(tag[b]){
			for(int i=L;i<=R;i++)nxt[i]=f[i]=tag[b],cntf[i]=1;
			tag[b]=0;
		}
		
		for(int i=l;i<=r;i++)nxt[i]=v;
		for(int i=R;i>=L;i--){
			if(nxt[i]>R)f[i]=nxt[i],cntf[i]=1;
			else f[i]=f[nxt[i]],cntf[i]=cntf[nxt[i]]+1;
		}
	}
	
	void change(int l,int r,int v){
		if(belong[l]==belong[r]){
			rebuild(belong[l],l,r,v);
			return;
		}
		rebuild(belong[l],l,br[belong[l]],v);
		rebuild(belong[r],bl[belong[r]],r,v);
		for(int i=belong[l]+1;i<belong[r];i++)tag[i]=v;
	}
	int qnxt(int x){return tag[belong[x]]?tag[belong[x]]:nxt[x];}
	int qf(int x){return tag[belong[x]]?tag[belong[x]]:f[x];}
	int qcntf(int x){return tag[belong[x]]?1:cntf[x];}
	
	int cnt[2010]; 
	

	void main(){
		cin>>n>>q;bsize=sqrt(n);
		nxt[n+2]=n+2;
		for(int i=1;i<=n;i++)belong[i]=(i-1)/bsize+1;
		for(int i=1;i<=belong[n];i++)bl[i]=(i-1)*bsize+1,br[i]=min(n,i*bsize);
		for(int i=1;i<=n;i++)cin>>a[i],pos[a[i]].push_back(i);
		for(int i=1;i<=q;i++)cin>>e[i].l>>e[i].r;
		solveMex();
		for(int i=1;i<=q;i++)qry[Mex[i]].push_back(i);
		for(int v=1;v<=400000;v++){
			for(auto id:qry[v]){
				if(v==1){
					ans[id]=e[id].r-e[id].l+1;
					continue;
				}
				int l=e[id].l,r=e[id].r;
				int now=l,sum=0;
				while(belong[now]<belong[r]&&belong[now]){
					sum+=qcntf(now),now=qf(now);
				}
				if(now>r+1){
					ans[id]=sum-1;
					continue;
				}
				while(qnxt(now)<=r+1&&qnxt(now))now=qnxt(now),sum++;
				ans[id]=sum;
			}
			if(pos[v].empty())break;
			int siz=(int)pos[v].size();
			for(int i=0;i<siz;i++){
				int R=pos[v][i],L=(i==0?1:pos[v][i-1]+1);
				int LL=L;
				if(qnxt(L)>pos[v][i])continue;
				while(L<R){
					int mid=(L+R+1)>>1;
					if(qnxt(mid)>pos[v][i])R=mid-1;
					else L=mid;
				}
				change(LL,L,pos[v][i]+1);
			}
			if(pos[v].back()<n)change(pos[v].back()+1,n,n+2);
		}
		for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
		
	}
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);

	Firefly::main();
	return 0;
}


```
