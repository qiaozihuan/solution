~~写这个题的时候看到码量吓哭了，我们这种蒟蒻也要写吗（）~~   

其实思路是比较简单的，我们考虑如何建表达式树，可以用一个栈来模拟括号，扫描字符串的时候遇到 `(` 入栈，遇到 `)` 出栈，考虑如何处理 `&`、`^`、`|`，我们遇到这种运算字符时可以先把比它优先级高的先处理完，然后把它扔到数组里等以后处理。遇到 `!` 的时候顺便处理一下即可。 

然后可以用动态开点线段树维护，处理的时候有三种状态：全是 $0$，全是 $1$，$0$ 与 $1$ 都有。我们可以用 $0/1/-1$ 来表示，线段树合并时处理一下即可。

代码如下~~我调了两个小时qwq~~ ：

```
#include<iostream>
#include<vector>
#include<stack>
using namespace std;
typedef long long ll;
const int N = 1e6 + 10;
const int M = 1e7 + 10;
int n,q,dep,deep[N],top,ttop;
int type[N],val[N],root,MAX=0;
string s;
stack<int> st;
vector<int> tr[N];
vector<int> Exp[N];
vector<int> Xor[N];
vector<int> And[N];
struct node{
	int ls, rs, typ, tag;
}t[M];
int make_e(int x,int y) {
	++top;
	tr[top].push_back(x);
	tr[top].push_back(y);
	return top;
}
void del_and(int dep) {
	if(And[dep].empty()) return;
	if(And[dep].size()==1) {
		Xor[dep].push_back(And[dep][0]);
		And[dep].clear();
		return;
	}
	int x=And[dep][0];
	for(int i=1;i<And[dep].size();i++) {
		x=make_e(x,And[dep][i]);
		type[x]=0;
	}
	And[dep].clear();
	Xor[dep].push_back(x);
	return;
}
void del_xor(int dep) {
	if(Xor[dep].empty()) return;
	if(Xor[dep].size()==1) {
		Exp[dep].push_back(Xor[dep][0]);
		Xor[dep].clear();
		return;
	}
	int x=Xor[dep][0];
	for(int i=1;i<Xor[dep].size();i++) {
		x=make_e(x,Xor[dep][i]);
		type[x]=1;
	}
	Xor[dep].clear();
	Exp[dep].push_back(x);
	return;
}
void del_exp(int dep,int flag) {
	if(Exp[dep].empty()) return;
	int x=Exp[dep][0];
	for(int i=1;i<Exp[dep].size();i++) {
		x=make_e(x,Exp[dep][i]);
		type[x]=2;
	}
	if(flag) {
		++top;
		tr[top].push_back(x);
		x=top;
		type[x]=-2;
	}
	if(dep==0) root=x;
	else And[dep-1].push_back(x);
	Exp[dep].clear();
	return;
}
void build_tree() {
	int flag=0;
	for(int i=1;i<=n;i++) {
		if(s[i]=='!') flag=!flag;
		else if(s[i]=='(') dep++,st.push(flag),flag=0;
		else if(s[i]==')') {
			int x=st.top();
			st.pop();
			del_and(dep),del_xor(dep),del_exp(dep,x);
			dep--;
		}
		else if(s[i]=='['){
			i++;
			int ans=0;
			while(s[i]>='0'&&s[i]<='9') ans=ans*10+(s[i]-'0'),i++;
			int x=++top;
			type[x]=-1,val[x]=ans;
			MAX=max(MAX,ans);
			if(flag) {
				tr[++top].push_back(x);
				type[top]=-2;
				x=top,flag=0;
			}
			And[dep].push_back(x);
		}
		else if(s[i]=='|') del_and(dep),del_xor(dep);
		else if(s[i]=='^') del_and(dep);
	}
	del_and(0),del_xor(0),del_exp(0,0);
}
int build(int l,int r,int x) {
	if(r<x) {
		++ttop;
		t[ttop]={0,0,0,0};
		return ttop;
	}
	if(l>=x) {
		++ttop;
		t[ttop]={0,0,1,0};
		return ttop;
	}
	int mid=(l+r)/2;
	int id=++ttop;
	t[id]={build(l,mid,x),build(mid+1,r,x),-1,0};
	return id;
}
void maketag(int x) {
	t[x].tag=!t[x].tag;
	if(t[x].typ!=-1) t[x].typ=!t[x].typ;
}
int cover(int x,int y,int typ) {
	int flag=t[x].typ;
	if(flag==0) {
		if(typ==0) return x;
		else return y;
	}
	if(flag==1) {
		if(typ==0) return y;
		else if(typ==1) {
			maketag(y);
			return y;
		}
		else return x;
	}
}
void pushdown(int x) {
	if(!t[x].tag) return;
	maketag(t[x].ls), maketag(t[x].rs);
	t[x].tag=0;
}
int hebing(int x,int y,int typ) {
	if(!x||!y) return  x|y;
	if (t[x].typ!=-1)return cover(x, y, typ);
	if (t[y].typ!=-1)return cover(y, x, typ);
	pushdown(x), pushdown(y);
	int lx=t[x].ls,rx=t[x].rs;
	int ly=t[y].ls,ry=t[y].rs;
	t[x].ls=hebing(lx,ly,typ);
	t[x].rs=hebing(rx,ry,typ);
	if(t[t[x].ls].typ==t[t[x].rs].typ&&t[t[x].ls].typ!=-1)
		t[x].typ=t[t[x].ls].typ;
	return x;
}
int dfs(int x) {
	if(type[x]==-1) return build(1,MAX,val[x]);
	if(type[x]==-2) {
		int y=dfs(tr[x][0]);
		maketag(y);
		return y;
	}
	int l=tr[x][0],r=tr[x][1];
	l=dfs(l),r=dfs(r);
	return hebing(l,r,type[x]);
}
int query(int x,int l,int r,int num) {
	if(t[x].typ!=-1) return t[x].typ;
	pushdown(x);
	int mid=(l+r)/2;
	if (num<=mid) return query(t[x].ls,l,mid,num);
	else return query(t[x].rs,mid+1,r,num);
}
int main(){
	cin>>n>>q>>s;
	s=" "+s;
	build_tree();
	int rt=dfs(root);
	while(q--) {
		int x;
		cin>>x;
		if(query(rt,1,MAX,x)) cout<<"True\n";
		else cout<<"False\n";
	}
	return 0;
}
```
