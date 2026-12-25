[题目跳楼机](https://www.luogu.com.cn/problem/P5586)

前置芝士：[可持久化平衡树](https://www.luogu.com.cn/problem/P3835)

# 正文开始

## 阅读理解：

给出一个序列，对这个序列执行以下操作：

- 输出 $\sum_{i=l}^{r}a_i$
- $\forall i\isin\lbrack l,r\rbrack$，$a_i=k$。
- $\forall i\isin\lbrack l,r\rbrack$，$a_i=a_i+k$。
- 将区间 $\lbrack l1,r1\rbrack$ 复制到 $\lbrack l2,r2\rbrack$ 处。
- 将区间 $\lbrack l1,r1\rbrack$ 与区间 $\lbrack l2,r2\rbrack$ 交换。
- 翻转 $\lbrack l,r\rbrack$。

强制在线

## 思路：

利用 FHQ Treap。

操作 $1$ 直接在上传时记一下和就可以了，操作 $2$、$3$、$6$ 就打上懒标记即可，很简单。

操作 $4$ 和 操作 $5$ 就分裂出五个区间，分别是：

1. $\lbrack1,l1-1\rbrack$。
2. $\lbrack l1,r1\rbrack$。
3. $\lbrack r1+1,l2-1\rbrack$。
4. $\lbrack l2,r2\rbrack$。
5. $\lbrack r2+1,n\rbrack$。

PS：当 $l2<l1$ 时，需要交换 $l1$ 与 $l2$。

操作 $4$ 就将区间 $1$ 利用可持久化复制一下，然后再将区间 $4$ 替换为复制出来的区间；操作 $5$ 只需要在合并时交换区间 $2$ 与 $4$ 的位置就行了。

## 代码：

需要注意的是如果单纯使用可持久化，会超空间，所以需要定期重构。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int mod=1e9+7;
int n,Q;
struct node {int key,ls,rs,pri,size,sum,set,add;bool rev;}t[4000005];
int cnt,root,last,b[300005],tp;
inline void read(int &x){
	x=0;
	char c=getchar();
	while(c<'0'||c>'9')c=getchar();
	while(c>='0'&&c<='9'){
		x=(x<<3)+(x<<1)+(c^48);
		c=getchar();
	}
}
void print(int x){
	if(x>9)print(x/10);
	putchar(x%10+'0');
}
inline int newNode(int x){
	cnt++;x%=mod;
	t[cnt].key=t[cnt].sum=x;
	t[cnt].pri=rand();
	t[cnt].size=1;
	t[cnt].set=-1;
	return cnt;
}
inline int add(int x,int y){return x+y>=mod?x+y-mod:x+y;}
inline int copy(int u){
	t[++cnt]=t[u];
	return cnt;
}
inline void change(int u,int k){
	t[u].add=0;
	t[u].set=t[u].key=(k%mod);
	t[u].sum=((ll)t[u].size*(k)%mod)%mod;
}
inline void modify(int u,int k){
	t[u].key=add(t[u].key,k);
	t[u].add=add(t[u].add,k);
	t[u].sum=(t[u].sum+(ll)t[u].size*k)%mod; 
}
inline void reve(int u){
	swap(t[u].ls,t[u].rs);
	t[u].rev^=1;
}
inline void push_down(int u){
	if(t[u].set!=-1||t[u].rev||t[u].add){
		if(t[u].ls)t[u].ls=copy(t[u].ls);
		if(t[u].rs)t[u].rs=copy(t[u].rs);
	}
	if(t[u].set!=-1)change(t[u].ls,t[u].set),change(t[u].rs,t[u].set),t[u].set=-1;
	if(t[u].add)modify(t[u].ls,t[u].add),modify(t[u].rs,t[u].add),t[u].add=0;
	if(t[u].rev)reve(t[u].ls),reve(t[u].rs),t[u].rev=0;
}
inline void Update(int u){
	t[u].size=t[t[u].ls].size+1+t[t[u].rs].size;
	t[u].sum=add(t[t[u].ls].sum,add(t[u].key,t[t[u].rs].sum));
}
inline void Split(int u,int k,int &L,int &R){
	if(!u){L=R=0;return ;}
	push_down(u);
	if(t[t[u].ls].size+1<=k){
		L=copy(u);
		Split(t[L].rs,k-t[t[L].ls].size-1,t[L].rs,R);
		Update(L);
	}
	else {
		R=copy(u);
		Split(t[R].ls,k,L,t[R].ls);
		Update(R);
	}
}
inline int Merge(int L,int R){
	if(!L||!R)return L+R;
	if(t[L].pri>t[R].pri){
		push_down(L),L=copy(L);
		t[L].rs=Merge(t[L].rs,R);
		Update(L);
		return L;
	}
	else {
		push_down(R),R=copy(R);
		t[R].ls=Merge(L,t[R].ls);
		Update(R);
		return R;
	}
}
inline void Query(int l,int r){
	int L,R,p;
	l^=last,r^=last;
	Split(root,r,L,R);
	Split(L,l-1,L,p);
	print((last=(t[p].sum%mod))),putchar('\n');
	root=Merge(Merge(L,p),R);
}
inline void Change(int l,int r,int k){
	int L,R,p;
	l^=last,r^=last,k^=last;
	Split(root,r,L,R);
	Split(L,l-1,L,p);
	p=copy(p);
	change(p,k);
	root=Merge(Merge(L,p),R);
}
inline void Modify(int l,int r,int k){
	int L,R,p;
	l^=last,r^=last,k^=last;
	Split(root,r,L,R);
	Split(L,l-1,L,p);
	p=copy(p);
	modify(p,k);
	root=Merge(Merge(L,p),R);
}
inline void Paste(int l1,int r1,int l2,int r2){
	int A,B,C,D,E,vis=0;
	l1^=last,r1^=last,l2^=last,r2^=last;
	if(l2<l1)swap(l1,l2),swap(r1,r2),vis=1;
	//分裂成 5 个区间
	//A：1~l1-1 
	//B：l1~r1
	//C：r1+1~l2-1
	//D：l2~r2
	//E：r2+1~n
	Split(root,r2,A,E);
	Split(A,l2-1,A,D);
	Split(A,r1,A,C);
	Split(A,l1-1,A,B);
	//复制区间 
	if(vis)B=copy(D);
	else D=copy(B);
	root=Merge(Merge(Merge(Merge(A,B),C),D),E);
}
inline void Swap(int l1,int r1,int l2,int r2){
	int A,B,C,D,E;
	l1^=last,r1^=last,l2^=last,r2^=last;
	if(l2<l1)swap(l1,l2),swap(r1,r2);
	//分裂成 5 个区间
	//A：1~l1-1 
	//B：l1~r1
	//C：r1+1~l2-1
	//D：l2~r2
	//E：r2+1~n
	Split(root,r2,A,E);
	Split(A,l2-1,A,D);
	Split(A,r1,A,C);
	Split(A,l1-1,A,B);
	//交换 B 和 D 
	root=Merge(Merge(Merge(Merge(A,D),C),B),E);
}
inline void Reve(int l,int r){
	int L,R,p;
	l^=last,r^=last;
	Split(root,r,L,R);
	Split(L,l-1,L,p);
	p=copy(p);
	reve(p);
	root=Merge(Merge(L,p),R);
}
inline int build(int u){
	if(!u)return 0;
	int rt=++cnt;
	t[rt]=t[u];
	t[rt].ls=build(t[rt].ls);
	t[rt].rs=build(t[rt].rs); 
	return cnt;
}
inline void dfs(int u){
	if(!u)return ;
	push_down(u);
	dfs(t[u].ls);
	b[++tp]=(t[u].key%mod);
	dfs(t[u].rs);
}
int build(int l,int r){
	if(l>r)return 0;
	int mid=l+r>>1;
	int u=newNode(b[mid]);	
	t[u].ls=build(l,mid-1);
	t[u].rs=build(mid+1,r);
	Update(u);
	return u;
}
signed main(){
	srand(time(NULL));
	read(n),read(Q);
	for(int i=1;i<=n;i++)read(b[i]);
	root=build(1,n);
	while(Q--){
		int op,l1,l2,r1,r2,k;
		read(op),read(l1),read(r1);
		if(op==1)Query(l1,r1);
		else if(op==2)read(k),Change(l1,r1,k);
		else if(op==3)read(k),Modify(l1,r1,k);
		else if(op==4)read(l2),read(r2),Paste(l1,r1,l2,r2);
		else if(op==5)read(l2),read(r2),Swap(l1,r1,l2,r2);
		else Reve(l1,r1);
		if(cnt>3000000){//重构 
			tp=0;
			dfs(root);
			root=cnt=0;
			root=build(1,n);
		}
	}
	tp=0;
	dfs(root);
	for(int i=1;i<=tp;i++)print(b[i]),putchar(' ');
	return 0;
}
```
