[题目跳楼机](https://www.luogu.com.cn/problem/P8659)

前置芝士：[可持久化普通平衡树](https://www.luogu.com.cn/problem/P3835)

# 正文开始

## 阅读理解：

给出一个序列，对这个序列执行以下操作：

- $\forall i\isin\lbrack l,r\rbrack$，$a_i=a_i+d$。
- 将区间 $\lbrack l2,r2\rbrack$ 复制到 $\lbrack l1,r1\rbrack$ 处。
- 输出 $\sum_{i=l}^{r}a_i$

## 思路：

利用 FHQ Treap。

操作一是比较常见的了，我们将区间 $\lbrack l,r\rbrack$ 分裂出来，再对这个区间打上懒标记，合并回去即可。

操作三也是基础，我们在上传时记一下即可。

对于操作二，我们可以先将区间 $\lbrack l2,r2\rbrack$ 分裂出来，然后利用可持久化复制这个子树，再将区间 $\lbrack l1,r1\rbrack$ 分裂出来，用复制出来的子树替换这个子树，最后合并回去即可。

## 代码：

需要注意的是如果单纯使用可持久化，会超空间，所以需要定期重构。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int n,Q;
struct node {int ls,rs,pri,size;ll key,sum,add;}t[4000005];
int cnt,root,tp;
ll b[300005];
inline void read(int &x){
	x=0;
	char c=getchar();
	while(c<'0'||c>'9')c=getchar();
	while(c>='0'&&c<='9'){
		x=(x<<3)+(x<<1)+(c^48);
		c=getchar();
	}
}
inline void read_long(ll &x){
	x=0;
	char c=getchar();
	while(c<'0'||c>'9')c=getchar();
	while(c>='0'&&c<='9'){
		x=(x<<3)+(x<<1)+(c^48);
		c=getchar();
	}
}
inline void print(ll x){
	if(x>9)print(x/10);
	putchar(x%10+'0');
}
inline int newNode(ll x){
	cnt++;
	t[cnt].key=t[cnt].sum=x;
	t[cnt].pri=rand();
	t[cnt].size=1;
	return cnt;
}
inline int copy(int u){
	t[++cnt]=t[u];
	return cnt;
}
inline void modify(int u,ll k){
	t[u].key=t[u].key+k;
	t[u].add=t[u].add+k;
	t[u].sum=t[u].sum+t[u].size*k; 
}
inline void push_down(int u){
	if(!t[u].add)return ;
	if(t[u].ls)t[u].ls=copy(t[u].ls);
	if(t[u].rs)t[u].rs=copy(t[u].rs);
	modify(t[u].ls,t[u].add),modify(t[u].rs,t[u].add);
	t[u].add=0;
}
inline void Update(int u){
	t[u].size=t[t[u].ls].size+1+t[t[u].rs].size;
	t[u].sum=t[t[u].ls].sum+t[u].key+t[t[u].rs].sum;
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
	Split(root,r,L,R);
	Split(L,l-1,L,p);
	print(t[p].sum),putchar('\n');
	root=Merge(Merge(L,p),R);
}
inline void Modify(int l,int r,ll k){
	int L,R,p;
	Split(root,r,L,R);
	Split(L,l-1,L,p);
	p=copy(p);
	modify(p,k);
	root=Merge(Merge(L,p),R);
}
inline void Paste(int l1,int r1,int l2,int r2){
	int L,R,p,l,r,P;
	//先分裂 [l2,r2] 
	Split(root,r2,L,R);
	Split(L,l2-1,L,p);
	//复制 
	int copy_p=copy(p);
	
	root=Merge(Merge(L,p),R);
	//在分裂 [l1,r1] 
	Split(root,r1,l,r);
	Split(l,l1-1,l,P);
	
	//用复制的替换原来的 
	root=Merge(Merge(l,copy_p),r);
}
inline void dfs(int u){
	if(!u)return ;
	push_down(u);
	dfs(t[u].ls);
	b[++tp]=t[u].key;
	dfs(t[u].rs);
}
inline int build(int l,int r){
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
	int A;read(A);
	read(n),read(Q);
	for(int i=1;i<=n;i++)read_long(b[i]);
	root=build(1,n);
	while(Q--){
		int op,l1,l2,r1,r2;ll k;
		read(op),read(l1),read(r1);
		if(op==1)read_long(k),Modify(l1,r1,k);
		else if(op==2)read(l2),read(r2),Paste(l1,r1,l2,r2);
		else Query(l1,r1);
		if(cnt>3000000){//重构 
			tp=0;
			dfs(root);
			root=cnt=0;
			root=build(1,n);
		}
	}
	return 0;
}
```
