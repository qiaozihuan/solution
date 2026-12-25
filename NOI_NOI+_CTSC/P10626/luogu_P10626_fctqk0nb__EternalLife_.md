给一个较为好写的解法吧。

首先考虑将 $\texttt{[a]}$ 看成在值域上区间 $[a,V]$ 都为 $1$。那么运算相当于区间的合并，如果能维护区间合并，那么查询时只需要判断 $x$ 这个位置是不是 $1$ 即可。于是考虑线段树合并。

对于每一个 $\texttt{[a]}$，我们维护一棵线段树。对于线段树中的每一个节点，维护 $tag_u,val_u$，$tag_u$ 表示当前区间是否进行 $0/1$ 翻转，$val_u=1/0/-1$ 分别表示当前区间全为 $1$/ 全为 $0$/$01$ 混合。然后维护全局 $0/1$ 翻转和合并时分讨一下即可。

考虑优化一下空间，容易发现其实全为 $1$ 的区间是不需要做区分的，于是可以共享，全为 $0$ 也是一样。

最后用双栈模拟一下表达式运算，其实是简单的。
:::success[3KB]
```
#include<bits/stdc++.h>
#define endl '\n'
using namespace std;
const int maxn=1e6+10;
const int maxv=1e9;
int n,q,rt[maxn];
struct seg{
	int tot=1,ls[30*maxn],rs[30*maxn];
	int tag[30*maxn],val[30*maxn];
	int flip(int id){
		if(!id) return 1;
		if(val[id]==1) return 0;
		if(val[id]==0) return 1;
		tag[id]^=1;
		return id;
	}
	void pushup(int id){
		if(val[ls[id]]==val[rs[id]]&&val[ls[id]]!=-1) val[id]=val[ls[id]];
		else val[id]=-1;
	}
	void pushdown(int id){
		if(!id) return;
		if(tag[id]){
			ls[id]=flip(ls[id]); rs[id]=flip(rs[id]);
			tag[id]=0;
		}
	}
	void modify(int &id,int ql,int qr,int l,int r){
		if(!id) id=++tot,val[id]=-1; 
		if(ql<=l&&r<=qr){
			val[id]=1; tag[id]=0; return;
		}
		pushdown(id);
		int mid=(l+r)>>1;
		if(ql<=mid) modify(ls[id],ql,qr,l,mid);
		if(mid<qr) modify(rs[id],ql,qr,mid+1,r);
		pushup(id);
	}
	int merge(int u,int v,int l,int r,char c){
		int a=val[u],b=val[v];
		if(a!=-1&&b!=-1){
			int res;
			if(c=='&') res=val[u]&val[v];
			else if(c=='|') res=val[u]|val[v];
			else res=val[u]^val[v];
			return res;
		}
		if(a!=-1){
			if(c=='&'){
				if(!a) return 0;
				return v;
			}
			if(c=='|'){
				if(a) return 1;
				return v;
			}
			if(c=='^'){
				if(!a) return v;
				return flip(v);
			}
		}
		if(b!=-1){
			if(c=='&'){
				if(!b) return 0;
				return u;
			}
			if(c=='|'){
				if(b) return 1;
				return u;
			}
			if(c=='^'){
				if(!b) return u;
				return flip(u);
			}
		}
		pushdown(u); pushdown(v);
		int mid=(l+r)>>1;
		ls[u]=merge(ls[u],ls[v],l,mid,c);
		rs[u]=merge(rs[u],rs[v],mid+1,r,c);
		pushup(u);
		return u;
	}
	int query(int id,int x,int l,int r){
		if(!id) return 0;
		if(val[id]!=-1) return val[id];
		pushdown(id);
		int mid=(l+r)>>1;
		if(x<=mid) return query(ls[id],x,l,mid);
		return query(rs[id],x,mid+1,r);
	}
}tr;
string s;
int cnt;
stack<int> val;
stack<char> op;
int get(char ch){
	if(ch=='!') return 4;
	if(ch=='&') return 3;
	if(ch=='^') return 2;
	return 1;
}
void apply(char c){
	if(c=='!'){
		int u=val.top(); val.pop();
		u=tr.flip(u);
		val.push(u);
	}
	else{
		int u=val.top(); val.pop();
		int v=val.top(); val.pop();
		u=tr.merge(u,v,1,maxv,c);
		val.push(u);
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>q;
	cin>>s; tr.val[1]=1;
	for(int i=0;i<s.size();i++){
		if(s[i]=='['){
			int x=0,j=i;
			while(j+1<s.size()&&s[j+1]>='0'&&s[j+1]<='9'){
				j++,x=x*10+(s[j]-'0');
			}
			tr.modify(rt[++cnt],x,maxv,1,maxv);
			val.push(rt[cnt]); i=j+1; 
		}
		else if(s[i]=='('||s[i]=='!') op.push(s[i]);
		else if(s[i]==')'){
			while(!op.empty()&&op.top()!='(') apply(op.top()),op.pop();
			if(!op.empty()&&op.top()=='(') op.pop();
		}
		else if(s[i]=='&'||s[i]=='|'||s[i]=='^'){
			while(!op.empty()&&op.top()!='('&&get(op.top())>=get(s[i])) apply(op.top()),op.pop();
			op.push(s[i]);
		}
	}
	while(!op.empty()) apply(op.top()),op.pop();
	int root=val.top();
	while(q--){
		int x; cin>>x;
		if(tr.query(root,x,1,maxv)) cout<<"True\n";
		else cout<<"False\n";
	}
 	return 0;
}

```
:::
