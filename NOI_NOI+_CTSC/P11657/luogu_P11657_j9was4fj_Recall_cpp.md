啥比卡空间题。

首先括号序列的区间翻转约等于没有，在数据结构上另维护一个反串即可。

求最长连续合法括号序列，考虑使用线段树。

把连续的合法括号序列去掉后，剩下的未匹配的括号一定形如前面一段 `)` 拼上后面一段 `(`。

合并的时候分类讨论一下。

- 左边 `(` 正好和右边 `)` 完全匹配。

跨过两端的答案即为左边最后一个 `)` 的位置减去右边最后一个 `(` 的位置再减去 $1$，因为这两个位置是取不到的。

- 左边 `(` 比右边 `)` 多。

左边最远能取到最后一个 `)` 的前一位。

设左边有 $x$ 个 `(`，右边最远能去到第 $x+1$ 个未匹配的 `)`。

- 左边 `(` 比右边 `)` 少。

大体思路和上面差不多。

所以线段树就要维护最后一个 `)` 和第一个 `(` 的位置、未匹配的左右括号个数。

然后找第 $k$ 个括号可以直接线段树上二分。

但是空间会爆炸。

于是考虑将线段树的叶子节点改成长度不小于 $B$ 的节点。

递归到这类节点直接暴力修改。

这个好像叫底层分块。

我取的 $B=40$，效率还可以。

代码如下，写的非常史。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define p_q priority_queue
#define pb push_back
#define mk make_pair
#define pii pair<int,int> 
#define ve vector
#define endl '\n'
#define fi first
#define se second
#define INF 0x3f3f3f3f
#define lowbit(x) (x&(-x))
namespace cute_fzj_kuai_ruarua{
	struct node{
		bool f;
		int id;
		int ans,suml,sumr,lstr,firl;
	}tr[8000005][2];
	stack<int>st;
	node init(string s,int l,int r){
		node ans;
//		cout<<s<<endl;
		int n=s.size()-1;
		int now=0;
		ans.firl=r+1;
		ans.lstr=l-1;
		ans.suml=0;
		ans.sumr=0;
		for(int i=1;i<=n;i++){
			if(s[i]=='('){
				st.push(i);
			}else{
				if(st.size()) st.pop();
				else{
					ans.sumr++;
					ans.lstr=i+l-1;
				}
			}
		}
		ans.suml=st.size();
		ans.ans=0;
		while(st.size()){
			ans.firl=l+st.top()-1;
			st.pop();
		}
		for(int i=1;i<=n;i++){
			for(int j=i;j<=n;j++){
				if(s[j]=='('){
					st.push(j);
				}else{
					if(st.size()){
						st.pop();
						if(!st.size()) ans.ans=max(ans.ans,j-i+1);
//						if(!st.size()){
//							cout<<i<<" "<<j<<endl;
//						}
					}else break;
				}
			}
			while(st.size()) st.pop();
		}
		return ans;
	}
	int tag[16000005],L[16000005],R[16000005];
	int n,q,a[4000005];
#define ls (x<<1)
#define rs (x<<1|1)
#define mid ((l+r)/2)
	void push_down(int x){
		tag[x]^=1;
		swap(tr[x][0],tr[x][1]);
		tr[x][0].f=0;
		tr[x][1].f=1;
	}
	void pushdown(int x){
		if(tag[x]){
			push_down(ls);
			push_down(rs);
			tag[x]=0;
		}
	}
	int findL(int x,int l,int r,int X,int f){
		if(r-l+1<=40){
			for(int i=l;i<=r;i++){
				int _=a[i]^tag[x]^f;
				if(_==0){
					st.push(i);
				}else if(st.size()) st.pop();
			}
			X--;
			while(X--) st.pop();
			int ans=st.top();
			while(st.size()) st.pop();
			return ans;
		}
		if(l==r) return l;
		pushdown(x);
		if(tr[rs][f].suml>=X) return findL(rs,mid+1,r,X,f);
		return findL(ls,l,mid,X-tr[rs][f].suml+tr[rs][f].sumr,f);
	}
	int findR(int x,int l,int r,int X,int f){
		if(r-l+1<=40){
			int now=0,ans=0;
			for(int i=l;i<=r;i++){
				int _=a[i]^tag[x]^f;
				if(_==0){
					st.push(i);
				}else{
					if(st.size()) st.pop();
					else{
						now++;
						if(now==X){
							ans=i;
							break;
						}
					}
				}
			}
			while(st.size()) st.pop();
			return ans;
		}
		if(l==r) return l;
		pushdown(x);
		if(tr[ls][f].sumr>=X) return findR(ls,l,mid,X,f);
		return findR(rs,mid+1,r,X-tr[ls][f].sumr+tr[ls][f].suml,f);
	}
	node merge(node x,node y){
		node z;
		z.f=x.f;
		z.id=min(x.id,y.id)/2;
		z.ans=max(x.ans,y.ans);
		if(x.suml==y.sumr){
			z.sumr=x.sumr;
			z.suml=y.suml;
			z.firl=y.firl;
			z.lstr=x.lstr;
			z.ans=max(z.ans,z.firl-z.lstr-1);
		}else if(x.suml<y.sumr){
			z.sumr=x.sumr+y.sumr-x.suml;
			z.lstr=y.lstr;
			z.suml=y.suml;
			z.firl=y.firl;
			z.ans=max(z.ans,findR(y.id,L[y.id],R[y.id],x.suml+1,y.f)-x.lstr-1);
		}else{
			z.sumr=x.sumr;
			z.lstr=x.lstr;
			z.suml=x.suml-y.sumr+y.suml;
			z.firl=x.firl;
			z.ans=max(z.ans,y.firl-findL(x.id,L[x.id],R[x.id],y.sumr+1,x.f)-1);
		}
		return z;
	}
	void pushup(int x){
		tr[x][0]=merge(tr[ls][0],tr[rs][0]);
		tr[x][1]=merge(tr[ls][1],tr[rs][1]);
	}
	void build(int x,int l,int r){
		L[x]=l;
		R[x]=r;
		if(r-l+1<=40){
			string s=" ",t=" ";
			for(int i=l;i<=r;i++){
				if(a[i]==0){
					s=s+'(';
					t=t+')';
				}else{
					s=s+')';
					t=t+'(';
				}
			}
			tr[x][0]=init(s,l,r);
			tr[x][1]=init(t,l,r);
			tr[x][0].id=x;
			tr[x][1].id=x;
			tr[x][0].f=0;
			tr[x][1].f=1;
//			cout<<t<<endl;
//			cout<<tr[x][1].sumr<<" "<<tr[x][1].suml<<" "<<tr[x][1].lstr<<" "<<tr[x][1].firl<<endl;
			return ;
		}
		build(ls,l,mid);
		build(rs,mid+1,r);
		pushup(x);
//		cout<<l<<" "<<r<<":\n";
//		cout<<tr[x][1].sumr<<" "<<tr[x][1].suml<<" "<<tr[x][1].lstr<<" "<<tr[x][1].firl<<endl;
	}
	void update(int x,int l,int r,int L,int R){
		if(L<=l&&r<=R){
			push_down(x);
			return ;
		}
		if(r-l+1<=40){
			string s=" ",t=" ";
			for(int i=l;i<=r;i++){
				if(L<=i&&i<=R) a[i]^=1;
				int _=(a[i]^tag[x]);
				if(_==0){
					s=s+'(';
					t=t+')';
				}else{
					s=s+')';
					t=t+'(';
				}
			}
			tr[x][0]=init(s,l,r);
			tr[x][1]=init(t,l,r);
			tr[x][0].id=x;
			tr[x][1].id=x;
			tr[x][0].f=0;
			tr[x][1].f=1;
			return ;
		}
		pushdown(x);
		if(L<=mid) update(ls,l,mid,L,R);
		if(R>mid) update(rs,mid+1,r,L,R);
		pushup(x);
	}
	node query(int x,int l,int r,int L,int R){
		if(L<=l&&r<=R) return tr[x][0];
		if(r-l+1<=40){
			node ans;
			string s=" ";
			for(int i=l;i<=r;i++){
				int _=(tag[x]^a[i]);
				if(L<=i&&i<=R){
					if(_==0) s=s+'(';
					else s=s+')';
				}
			}
			ans=init(s,max(l,L),min(r,R));
			ans.f=0;
			ans.id=x;
			return ans;
		}
		pushdown(x);
		if(R<=mid) return query(ls,l,mid,L,R);
		if(L>mid) return query(rs,mid+1,r,L,R);
		return merge(query(ls,l,mid,L,R),query(rs,mid+1,r,L,R));
	}
	void main(){
		cin>>n>>q;
		for(int i=1;i<=n;i++) cin>>a[i];
		build(1,1,n);
//		cout<<tr[1][0].ans<<endl;
		int lstans=0;
		while(q--){
			int opt,l,r;
			cin>>opt>>l>>r;
			l=(l+lstans)%n+1;
			r=(r+lstans)%n+1;
			if(l>r) swap(l,r);
			if(opt==1){
				lstans=query(1,1,n,l,r).ans;
				cout<<lstans<<endl;
			}else{
				update(1,1,n,l,r);
			}
		}
	}
}
using namespace cute_fzj_kuai_ruarua;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cute_fzj_kuai_ruarua::main();
	return 0;
}
```

upd：括号打反了一个。
