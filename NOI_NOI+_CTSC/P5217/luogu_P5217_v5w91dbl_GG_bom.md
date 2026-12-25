## 本题思路：
这道题是文艺平衡树的模板题。我们发现对于字符串的操作其实只有插入，删除，翻转一个区间，查询当前的第 $x$ 的字符，查询原本存在的一个字符现在在哪里和区间元素种类个数。这些操作文艺平衡树都能实现。

文艺平衡树和普通平衡树不同的地方就在于分裂操作，普通平衡树是按照权值分裂，而文艺平衡树是按照子树大小，分裂出前面 $k$ 个字符所组成的平衡树。
```cpp
void split(int p,int &x,int &y,int k){
	if(!p){x=y=0;return;}
	if(tr[p].add){chuan(p);}
	if(tr[ls].siz>=k) y=p,split(ls,x,ls,k),wei(y);
	else x=p,split(rs,rs,y,k-tr[ls].siz-1),wei(x);
}
```

考虑实现：

1. 插入删除就直接分裂出来即可，没有什么难点。

2. 翻转操作的话我们可以打懒标记，如果当前的懒标记为一的话就交换左右儿子即可。

3. 输出原本存在的一个字符现在在哪里这一步我们可以考虑给每一个节点记录父亲节点是多少（删除的就是负一，遇见直接输出零即可）。我们就记录每个初始字符所对应的节点编号，直接跳父亲节点到根之后从根一路把懒标记传下直到回到需要查的节点（可以开一个队列，记录一路到根的结点编号，从队末开始下传懒标记）。然后考虑是多少，自己及自己的左子树肯定合法，其次就是如果每一次跳父亲时当前节点是其父亲的右子树，那么其父的左子树及其父也合法，直接求即可。

4. 输出第 $x$ 个字符直接分裂出来即可。

5. 区间元素种类个数因为只有二十六个字符，我们给每一个节点都记录一下自己子树中每个字符分别出现多少，出现的就给种类数加一即可。

## 本题代码：
```cpp
#include<bits/stdc++.h>
#define ls tr[p].ch[0]
#define rs tr[p].ch[1]
#define int long long
using namespace std;
struct f{char x;int rnd,siz,add,fa,ch[2],chh[26],ans;}tr[200005];
void wei(int p){
	tr[p].fa=0;
	tr[ls].fa=p,tr[rs].fa=p;tr[p].siz=1+tr[ls].siz+tr[rs].siz;
	tr[p].ans=0;
	for(int i=0;i<26;i++){
		tr[p].chh[i]=0;
		if(tr[p].x-'a'==i) tr[p].chh[i]=1;
		tr[p].chh[i]+=tr[ls].chh[i]+tr[rs].chh[i];
		tr[p].ans+=(tr[p].chh[i]>0?1:0);
	}
}
void chuan(int p){tr[ls].add=1-tr[ls].add;tr[rs].add=1-tr[rs].add;swap(tr[p].ch[0],tr[p].ch[1]);tr[p].add=0;}
void split(int p,int &x,int &y,int k){
	if(!p){x=y=0;return;}
	if(tr[p].add){chuan(p);}
	if(tr[ls].siz>=k) y=p,split(ls,x,ls,k),wei(y);
	else x=p,split(rs,rs,y,k-tr[ls].siz-1),wei(x);
}
void merge(int &p,int x,int y){
	if(!x||!y){p=x+y;return;}
	if(tr[x].add) chuan(x);if(tr[y].add) chuan(y);
	if(tr[x].rnd<=tr[y].rnd) p=x,merge(rs,rs,y);
	else p=y,merge(ls,x,ls);
	wei(p);
}
int cnt;
int add(char p){
	tr[++cnt].rnd=rand();tr[cnt].siz=1,tr[cnt].x=p;
	tr[cnt].chh[p-'a']++;tr[cnt].ans=1;return cnt;
}
int id[100005],root;
int st[100005],top;
int cha(int p){
	p=id[p];
	if(tr[p].fa==-1) return 0;
	top=0;
	while(p){st[++top]=p;p=tr[p].fa;}
	for(int i=top;i>=1;i--){if(tr[st[i]].add) chuan(st[i]);}
	int ans=tr[tr[st[1]].ch[0]].siz+1;
	for(int i=2;i<=top;i++){if(tr[st[i]].ch[1]==st[i-1]){ans+=tr[tr[st[i]].ch[0]].siz+1;}}
	return ans;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0); 
	srand(time(0));
	int n,m;cin>>n>>m;
	for(int i=1;i<=n;i++){
		char x;cin>>x;
		merge(root,root,add(x));id[i]=cnt;
	}
	while(m--){
		char op;cin>>op;
		if(op=='I'){
			int l;char r;cin>>l>>r;
			int x,y;split(root,x,y,l);merge(x,x,add(r));merge(root,x,y);
		}
		if(op=='D'){
			int k,l,r,z; cin>>k;
			split(root,l,r,k);split(l,l,z,tr[l].siz-1);
			tr[z].fa=-1;merge(root,l,r);
		}
		if(op=='R'){
			int l,r;cin>>l>>r;
			int x,y,z;
			split(root,x,y,l-1);
			split(y,y,z,r-l+1);
			tr[y].add=1-tr[y].add;merge(y,y,z),merge(root,x,y);
		}
		if(op=='P'){
			int x;cin>>x;cout<<cha(x)<<'\n';
		}
		if(op=='T'){
			int x;cin>>x;
			int l,r,z;split(root,l,r,x-1);
			split(r,r,z,1);cout<<tr[r].x<<'\n';
			merge(r,r,z),merge(root,l,r);
		}
		if(op=='Q'){
			int l,r;cin>>l>>r;
			int x,y,z;
			split(root,x,y,l-1);
			split(y,y,z,r-l+1);
			cout<<tr[y].ans<<'\n';merge(y,y,z),merge(root,x,y);
		}
	}
	return 0;
}
```
