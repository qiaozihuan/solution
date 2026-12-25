# Solution

orz captain wt。

提供一个无脑线段树合并的做法。

-------

本题难点：建立表达式树。

稍微讲一下怎么建立表达式树，毕竟我写了一个多小时。

从左往右扫描 $\texttt S$。遇到 `(` 加栈，遇到 `)` 弹栈。加栈的时候还要找一下前面有多少个 `!`，如果有奇数个整个表达式要取反。

遇到 `[`，暴力往后找到 `]`，中间的数分离出来当做最小单元，同样要判断前面有多少个 `!`。

栈有很多层，每一层维护：当前 `&` 极长的可以继续添加的连续后缀，每个 `&` 连续段当做一个单元并维护这样单元的极长的可以继续添加的 `^` 连续后缀，并且把这样的后缀当做单元维护可以继续添加的 `|` 连续后缀。

---------

然后是线段树合并部分。

使用动态开点线段树。线段树每个区间维护：

1. 最终函数值有多少个 $1$；
2. 这段区间的长度（没必要，但是我这么写了。）；
3. 这段区间是否翻转（用于处理异或操作的懒标记）；
4. 这段区间是否全部为 $0/1$（也没必要，但我这么写了。）

差不多 $3 \times 10^7$ 个节点就够了。

~~赞美日本人不卡空间。~~

在线段树合并的过程中，如果某个线段树全为 $0/1$，就可以直接再另一棵上打标记，并且将这棵线段树垃圾回收。

复杂度 $O(n \log n)$，常数不大。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10,MAXM=3e7+10,INF=1000000000;
int n,q,nd,op[MAXN],v[MAXN],rt[MAXN];
vector<int> G[MAXN]; 
string S;
namespace DS {
	struct INFO {int len,sum;bool flp,cov0,cov1;}t[MAXM];
	int tot,lson[MAXM],rson[MAXM];
	queue<int> bin;
	#define mid (l+r>>1)
	int get_node(int op,int len) {
		int id;
		if(!bin.empty()) id=bin.front(),bin.pop();
		else id=++tot;
		lson[id]=rson[id]=0;
		if(op==1) t[id]={len,len,0,0,1};
		else if(op==0) t[id]={0,len,0,1,0};
		else t[id]={0,len,0,0,0};
		return id;
	}
	void del(int u) {
		bin.push(u);
		if(lson[u]) del(lson[u]);
		if(rson[u]) del(rson[u]);
		return ;	
	}
	void push_up(int u) {
		t[u].len=t[lson[u]].len+t[rson[u]].len;
		if(t[u].len==0) t[u].cov0=1,del(lson[u]),del(rson[u]),lson[u]=rson[u]=0;	
		else if(t[u].len==t[u].sum) t[u].cov1=1,del(lson[u]),del(rson[u]),lson[u]=rson[u]=0;
		return ;
	}
	int build(int l,int r,int lim) { //<=lim 为 1 
		if(r<lim) return get_node(0,r-l+1);
		if(l>=lim) return get_node(1,r-l+1);
		int u=get_node(-1,r-l+1);
		lson[u]=build(l,mid,lim),rson[u]=build(mid+1,r,lim);
		return push_up(u),u;
	}
	void flip(int u) {
		t[u].flp^=1,t[u].len=t[u].sum-t[u].len;
		if(t[u].cov0) t[u].cov0=0,t[u].cov1=1,t[u].flp=0;
		else if(t[u].cov1) t[u].cov1=0,t[u].cov0=1,t[u].flp=0;
		return ;
	}
	void push_down(int u,int l,int r) {
		if(!lson[u]) {
			if(t[u].cov0) lson[u]=get_node(0,mid-l+1),rson[u]=get_node(0,r-mid);
			else lson[u]=get_node(1,mid-l+1),rson[u]=get_node(1,r-mid);
			return t[u].flp=0,void();
		}
		if(t[u].flp) flip(lson[u]),flip(rson[u]);
		return t[u].flp=0,void();
	}
	/*
	op=0 表示 &
	op=1 表示 ^
	op=2 表示 | 
	*/
	int merge(int u,int v,int l,int r,int op) {
		if(t[u].cov0) {
			if(op==1||op==2) return del(u),v;
			return del(v),u;	
		}
		if(t[u].cov1) {
			if(op==0) return del(u),v;
			if(op==1) return flip(v),del(u),v;
			return del(v),u;
		}
		if(t[v].cov0) {
			if(op==1||op==2) return del(v),u;
			return del(u),v;
		}
		if(t[v].cov1) {
			if(op==0) return del(v),u;
			if(op==1) return flip(u),del(v),u;
			return del(u),v;
		}
		push_down(u,l,r),push_down(v,l,r);
		lson[u]=merge(lson[u],lson[v],l,mid,op),rson[u]=merge(rson[u],rson[v],mid+1,r,op);
		return bin.push(v),u;
	}
	int query(int u,int l,int r,int pos) {
		if(t[u].cov0) return 0;
		if(t[u].cov1) return 1;
		int tans=-1;
		if(pos<=mid) tans=query(lson[u],l,mid,pos);
		else tans=query(rson[u],mid+1,r,pos);
		if(t[u].flp) tans^=1;
		return tans;	
	}
}
int tdep,rts;
vector<int> EXP[MAXN];
vector<int> XOR[MAXN];
vector<int> AND[MAXN];
int merge(int u,int v) {
	return ++nd,G[nd].push_back(u),G[nd].push_back(v),nd;	
}
void del_and(int dep) {
	if(AND[dep].empty()) return ;
	if(AND[dep].size()==1) return XOR[dep].push_back(AND[dep][0]),AND[dep].clear(),void();
	int t=AND[dep][0];
	ffor(i,1,AND[dep].size()-1) {
		int k=merge(t,AND[dep][i]);
		op[k]=0,t=k;	
	}
	return AND[dep].clear(),XOR[dep].push_back(t),void();
}
void del_xor(int dep) {
	if(XOR[dep].empty()) return ;
	if(XOR[dep].size()==1) return EXP[dep].push_back(XOR[dep][0]),XOR[dep].clear(),void();
	int t=XOR[dep][0];
	ffor(i,1,XOR[dep].size()-1) {
		int k=merge(t,XOR[dep][i]);
		op[k]=1,t=k;	
	}
	return XOR[dep].clear(),EXP[dep].push_back(t),void();
}
void del_EXP(int dep,int ops) {
	if(EXP[dep].empty()) return ;
	int t=EXP[dep][0];
	ffor(i,1,EXP[dep].size()-1) {
		int k=merge(t,EXP[dep][i]);
		op[k]=2,t=k;	
	}
	if(ops) ++nd,G[nd].push_back(t),op[nd]=-2,t=nd;
	if(dep==0) rts=t;
	else AND[dep-1].push_back(t);
	return EXP[dep].clear(),void();
}
//-1 啥都没有 -2 是取反 
void dfs(int u) {
	if(op[u]==-1) return rt[u]=DS::build(1,INF,v[u]),void();
	if(op[u]==-2) return dfs(G[u][0]),rt[u]=rt[G[u][0]],DS::flip(rt[u]),void();
	dfs(G[u][0]),dfs(G[u][1]);
	rt[u]=DS::merge(rt[G[u][0]],rt[G[u][1]],1,INF,op[u]);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q>>S,S="&"+S;
	stack<int> st;
	int flg_not=0;
	ffor(i,1,n) {
		if(S[i]=='!') flg_not^=1;
		else if(S[i]=='(') tdep++,st.push(flg_not),flg_not=0;	
		else if(S[i]==')') {
			int tv=EXP[tdep][0],op=st.top(); st.pop();
			del_and(tdep),del_xor(tdep),del_EXP(tdep,op),tdep--;
		}
		else if(S[i]=='[') {
			int id=0;
			i++;
			while(S[i]>='0'&&S[i]<='9') id=id*10+(S[i]-'0'),i++;
			int tval=++nd;
			op[tval]=-1,v[tval]=id;
			if(flg_not) ++nd,G[nd].push_back(tval),op[nd]=-2,tval=nd;
			flg_not=0;
			AND[tdep].push_back(tval);
		}
		else if(S[i]=='|') del_and(tdep),del_xor(tdep);	
		else if(S[i]=='^') del_and(tdep);
		else ;
	}
	del_and(0),del_xor(0),del_EXP(0,0);
	dfs(rts);
	ffor(i,1,q) {
		int x;
		cin>>x;
		if(DS::query(rt[rts],1,INF,x)) cout<<"True\n";
		else cout<<"False\n";
	}
	return 0;
}
```
