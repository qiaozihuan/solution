模拟赛考场做法。大心脏最后一分钟通过小样例，没测大样例过了。

前置知识：珂朵莉树，树状数组。

我们先看 $a_i=0$，可以发现，这个区间是包含关系。容易证明，一组包含关系移动后还是包含。

所以我们按照 $b$ 排序，每次修改是一个前缀。我们用珂朵莉树维护两种，一个是左端点对齐的段，一个是右端点对齐的段。考虑怎么计算贡献。

两种是一样的，我们以左端点对齐举例。贡献无非只有两种，一个是左端点对齐，一个是右端点对子。对于前者，是一个区间加，后者发现跟长度 $len$ 有关。考虑左端点对齐到目标右端点的差为 $x$，那么贡献为 $x-len$。我们依然区间加 $x$，对于 $len$ 互不影响，我们分别记录 $len$ 的负贡献次数即可。

以上是 $a=0$ 的做法，只需要维护区间加单点查询，可以用树状数组节省代码长度。

发现这个东西有很多分，于是从这里入手，考虑 $a=0$ 带来的性质。此时，有包含关系，所以我们的正解也从这个方向入手。

可以发现，两个区间包含有充分条件，也就是都对齐过左端点或者都对齐过右端点。

那么有个很舒服的想法，就是我们考虑第一次走的左边还是右边，根据这个东西分类讨论两种贡献。分开算显然对答案没有影响，所以也就是需要在原本的基础上维护单点插入。

这里比较复杂，我想出来的实现是直接把种类（对齐左端点还有右端点）设置为 $-1$，数量只有 $n$ 个，直接跳过就行。然后每次插入时，为了维护前面的区间加，我们插入直接清空当前的点。

举个例子，假设有三个位置，需要对 $1\sim 3$ 中所有插入过的做区间加。比如第二个点还没插入，也就是 $(0,0,0)\to (2,0,2)$。这里我们直接加，$(0,0,0)\to (2,2,2)$，当第二个点插入，直接清空 $(2,2,2)\to (2,0,2)$。这样就维护好了。

这里是代码，珂朵莉树的实现比较复杂（不太会），可以看看 solve 函数的实现。

```c++
#include<bits/stdc++.h>
#define int long long
#define lowbit(x) (x&-x)
using namespace std;

namespace Firefly{

	int n,q;
	const int N=2e5+10;
	int a[N],b[N],qry[N];
	int premax[N],premin[N],len[N];

	struct node{
		int l,r,tim,id;
	}e[N],t[N],nd[N];
	int tote,tott;

	vector<int>vec[N];
	int ans[N];
	
	struct BIT{
		int c[N];
		void init(){for(int i=0;i<N;i++)c[i]=0;}
		void change(int pos,int v){while(pos<=n)c[pos]+=v,pos+=lowbit(pos);}
		int getsum(int pos){
			int ret=0;
			while(pos)ret+=c[pos],pos-=lowbit(pos);
			return ret;
		}
		int query(int l,int r){
			return getsum(r)-getsum(l-1);
		}
		void cg(int l,int r,int v){
			change(l,v);
			change(r+1,-v);
		}
	}bit1,bit2;
	

	set<int>st;
	int col[N],type[N];
	
	int qcol(int x){
		auto it=st.upper_bound(x);
		return col[*(--it)];
	}
	int qtype(int x){
		auto it=st.upper_bound(x);
		return type[*(--it)];
	}

	void modify(int x){
		auto it=st.begin();
		vector<int>del;
		int lim=n;
		int left=0,right=0;
		while(*it<=n){
			int l=*it;
			++it;
			int r=*it;--r;
			
			
			if(type[l]==-1){
				del.push_back(l);
				continue;
			}
			
			
			if(type[l]==0){
				int c=col[l];
				if(x>=c&&x<=c+len[l]){
					lim=l-1;
					break;
				}
				
				del.push_back(l);
				
				if(x<c)bit1.cg(l,r,c-x),left=1;
				else if(x>c+len[r])bit1.cg(l,r,x-c),bit2.cg(l,r,1),right=1;
				else{
					int L=l,R=r;
					while(L<R){
						int mid=(L+R+1)>>1;
						if(x<c||x>c+len[mid])L=mid;
						else R=mid-1;
					}
					lim=L;
					r=lim;
					if(x<c)bit1.cg(l,r,c-x),left=1;
					else if(x>c+len[r])bit1.cg(l,r,x-c),bit2.cg(l,r,1),right=1;
					break;
				}
			}
			else{
				int c=col[l];
				if(x>=c-len[l]&&x<=c){
					lim=l-1;
					break;
				}
				del.push_back(l);
				if(x>c)bit1.cg(l,r,x-c),right=1;
				else if(x<c-len[r])bit1.cg(l,r,c-x),bit2.cg(l,r,1),left=1;
				else{
					int L=l,R=r;
					while(L<R){
						int mid=(L+R+1)>>1;
						if(x<c-len[mid]||x>c)L=mid;
						else R=mid-1;
					}
					lim=L;
					r=lim;
					if(x>c)bit1.cg(l,r,x-c),right=1;
					else if(x<c-len[r])bit1.cg(l,r,c-x),bit2.cg(l,r,1),left=1;
					break;
				}
			}
		}
		
		if(!left&&!right)return;
		if(lim==0)return;
		type[lim+1]=qtype(lim+1),col[lim+1]=qcol(lim+1);
		for(int tmp:del)st.erase(tmp);
		if(left)type[1]=0,col[1]=x;
		else type[1]=1,col[1]=x;
		st.insert(lim+1);
		st.insert(1);
	}

	void solve(bool t){
		if(n==0)return;
		sort(nd+1,nd+n+1,[](node x,node y){return x.r-x.l<y.r-y.l;});
		for(int i=1;i<=q;i++)vec[i].clear();
		for(int i=1;i<=n;i++)vec[nd[i].tim].push_back(i),len[i]=nd[i].r-nd[i].l;
		st.clear();
		bit1.init(),bit2.init();
		st.insert(n+1);st.insert(1);
		memset(col,0,sizeof col);
		memset(type,-1,sizeof type);
		for(int i=1;i<=q;i++){
			modify(qry[i]);
			for(int j:vec[i]){
				col[j+1]=qcol(j+1);
				type[j+1]=qtype(j+1);
				st.insert(j+1);
				st.insert(j);
				type[j]=t;
				bit1.cg(j,j,-bit1.getsum(j));
				bit2.cg(j,j,-bit2.getsum(j));
				if(t==0)bit1.cg(j,j,abs(qry[i]-nd[j].l));
				else bit1.cg(j,j,abs(qry[i]-nd[j].r));
				col[j]=qry[i];
			}
		}
		for(int i=1;i<=n;i++){
			
			ans[nd[i].id]=bit1.getsum(i)-bit2.getsum(i)*len[i];
		}
	}

	void main(){
		cin>>n>>q;
		for(int i=1;i<=n;i++)cin>>a[i]>>b[i];
		for(int i=1;i<=q;i++)cin>>qry[i];
		premin[0]=0x3f3f3f3f,premax[0]=-0x3f3f3f3f;
		for(int i=1;i<=q;i++)premin[i]=min(premin[i-1],qry[i]);
		for(int i=1;i<=q;i++)premax[i]=max(premax[i-1],qry[i]);
		int P=n;
		for(int i=1;i<=n;i++){
			int l=a[i],r=b[i];
			if(premin[q]>=l&&premax[q]<=r)continue;
			
			int L=1,R=q;
			while(L<R){
				int mid=(L+R)>>1;
				if(premin[mid]<l||premax[mid]>r)R=mid;
				else L=mid+1;
			}
			if(premin[L]<l)e[++tote]={l,r,L,i};
			else t[++tott]={l,r,L,i};
		}
		n=tote;
		for(int i=1;i<=n;i++)nd[i]=e[i];
		solve(0);
		n=tott;
		for(int i=1;i<=n;i++)nd[i]=t[i];
		solve(1); 
		for(int i=1;i<=P;i++)cout<<ans[i]<<'\n';
	}
}
signed main(){
	freopen("walls.in","r",stdin);
	freopen("walls.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);

	Firefly::main();
	return 0;
}
```
