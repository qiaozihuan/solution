先看我们要维护什么东西。

首先这个游戏的规则就是 Nim 游戏的规则，考虑 Nim 游戏的结论：如果石子的异或和为 $0$，则后手必胜，否则先手必胜。

然后来看必胜策略是什么，对于先手来说，他要使得石子的异或和为 $0$，这样在后手看来，自己是必败的。

考虑取什么样的石子可以使异或和为 $0$。

设所有进行游戏的石子的异或和为 $y$，当前考虑的是 $a_i$。

则其他石子的异或和为 $y \oplus a_i$，要使异或和为 $0$，$a_i$ 也应该变成 $y \oplus a_i$。

由于只能取石子，所以要满足 $a_i \ge y \oplus a_i$。

因为异或可以看成不进位的加法，所以上面的条件就相当于对于 $y$ 的二进制最高位来说，$a_i$ 的这一位应该为 $1$。

现在我们要维护两个东西：区间异或和，区间二进制每一位出现的次数。

接着来看修改操作。

区间最值操作，这个肯定是吉司机了。

现在还需要维护：最小值，次小值，最小值出现次数。

然后来看 $tag$ 该怎么打。

首先，对于每位出现的次数，可以先减去原来最小值的贡献，在加上新值的贡献。

异或和直接做不好做，所以用出现的次数的奇偶性来求。

代码如下。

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
	int n,q,a[200005];
	struct node{
		int mn,mnn,ans[31],val,cnt;
		node(){
			mn=2147483646;
			mnn=2147483647;
			for(int i=0;i<=30;i++) ans[i]=0;
			val=0;
			cnt=0;
		}
	}tr[800005];
	int tag[800005];
#define ls (x<<1)
#define rs (x<<1|1)
#define mid ((l+r)/2)
	node merge(node x,node y){
		node z;
		z.val=x.val^y.val;
		for(int i=0;i<=30;i++){
			z.ans[i]=x.ans[i]+y.ans[i];
		}
		z.mn=min(x.mn,y.mn);
		if(x.mn==z.mn) z.cnt+=x.cnt;
		if(y.mn==z.mn) z.cnt+=y.cnt;
		if(x.mn!=z.mn) z.mnn=min(z.mnn,x.mn);
		if(x.mnn!=z.mn) z.mnn=min(z.mnn,x.mnn);
		if(y.mn!=z.mn) z.mnn=min(z.mnn,y.mn);
		if(y.mnn!=z.mnn) z.mnn=min(z.mnn,y.mnn);
		return z;
	}
	void pushup(int x){
		tr[x]=merge(tr[ls],tr[rs]);
	}
	void push_down(int x,int k){
		tr[x].val=0;
		for(int i=0;i<=30;i++){
			if((tr[x].mn>>i)&1){
				tr[x].ans[i]-=tr[x].cnt;
			}
		}
		for(int i=0;i<=30;i++){
			if((k>>i)&1){
				tr[x].ans[i]+=tr[x].cnt;
			}
			if(tr[x].ans[i]&1){
				tr[x].val+=(1<<i);
			}
		}
		tr[x].mn=k;
		tag[x]=k;
	}
	void pushdown(int x){
		if(tag[x]==-1) return ;
		if(tr[ls].mn<tr[x].mn) push_down(ls,tag[x]);
		if(tr[rs].mn<tr[x].mn) push_down(rs,tag[x]);
		tag[x]=-1;
	}
	void build(int x,int l,int r){
		tag[x]=-1;
		if(l==r){
			tr[x].val=a[l];
			tr[x].mn=a[l];
			tr[x].cnt=1;
			for(int i=0;i<=30;i++){
				if((a[l]>>i)&1) tr[x].ans[i]=1;
			}
			return ;
		}
		build(ls,l,mid);
		build(rs,mid+1,r);
		pushup(x);
	}
	void update(int x,int l,int r,int L,int R,int k){
		if(tr[x].mn>=k) return ;
		if(l==r){
			if(tr[x].mn<k){
				tr[x].mn=k;
				tr[x].val=k;
				for(int i=0;i<=30;i++){
					tr[x].ans[i]=0;
					if((k>>i)&1) tr[x].ans[i]=1;
				}
			}
			return ;
		}
		if(L<=l&&r<=R){
			if(tr[x].mn<k&&k<tr[x].mnn){
				push_down(x,k);
				return ;
			}
		}
		pushdown(x);
		if(L<=mid) update(ls,l,mid,L,R,k);
		if(R>mid) update(rs,mid+1,r,L,R,k);
		pushup(x);
	}
	node query(int x,int l,int r,int L,int R){
		if(L<=l&&r<=R) return tr[x];
		pushdown(x);
		if(R<=mid) return query(ls,l,mid,L,R);
		if(L>mid) return query(rs,mid+1,r,L,R);
		return merge(query(ls,l,mid,L,R),query(rs,mid+1,r,L,R));
	}
	void main(){
		cin>>n>>q;
		for(int i=1;i<=n;i++) cin>>a[i];
		build(1,1,n);
		while(q--){
			int opt,l,r,x;
			cin>>opt>>l>>r>>x;
			if(opt==1) update(1,1,n,l,r,x);
			else{
				node ans=query(1,1,n,l,r);
				int val=(ans.val^x);
				if(!val){
					cout<<0<<endl;
					continue;
				}
				int id=0;
				for(int i=30;i>=0;i--){
					if((val>>i)&1){
						id=i;
						break;
					}
				}
				int _=ans.ans[id];
				if(x>(x^val)) _++;
				cout<<_<<endl;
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
