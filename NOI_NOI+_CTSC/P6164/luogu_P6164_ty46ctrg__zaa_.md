我们模板题当然要使用后缀平衡树了。

## 原理
我们用平衡树上每个节点代表一个后缀，这个树肯定是一个二叉搜索树，然后对于每个节点都有一个权值，每个节点的左子树里面的所有权值小于这个节点的权值，右边的大于这个节点的权值。由此可以知道，我们的后缀平衡树每个节点的权值应该是这个节点所代表的后缀的字典序大小。然后我们往前面依次插入一个字符（相当于插入一个后缀），我们走到一个节点比较它和左右儿子字典序大小，看是在左右儿子哪一边，然后递归下去。

问题就来了，我们如何比较两个后缀的字典序大小呢，显然可以用二分哈希，但是加上平衡树的一个  不就有两只 $\log$ 了吗，所以我们考虑优化。我们仔细一想，发现后缀平衡树相当于给每个后缀进行排序，所以我们直接用后缀数组就行了，然后就可以比较大小了！！！

这，当然不对，我如果使用后缀数组，我要构建平衡树干什么，好看吗？转念一想，既然后缀数组和后缀平衡树的用法大致相同，那么我们也就可以模仿后缀数组的比较方式。然后回去看SA后缀数组学习笔记，发现后缀数组的比较方式是知道 $s[i,i+k-1]$ 和 $s[i+k,i+2\times k-1]$ 的排名，去得到 $s[i,i+2\times k-1]$ 的排名，也就是说我们是通过已知的排名可以得到新的排名，那么我们后缀平衡树似乎也可以用已知的排名得到新的排名，比如，我现在有两个以 $x,y$ 开头的后缀，我们首先比较 $S_x$ 和 $S_y$，然后如果相同，就比较 $x+1$ 和 $y+1$ 这两个后缀的值，因为我们是知道这两个值的大小关系的（是往前面加入的），所以直接可以比较出来了。如果想要往后面插就比较前缀就可以了（但这个就好像不能代替后缀数组了），不管你怎么插，只要比较的前一个东西是之前插过的且和它相连，你就可以比较了（树上的就是它的父亲）。

然后代码如下：
```cpp
inline int chk(int x,int y){
	if(s[x]>s[y]||s[x]==s[y]&&tr[x+1].v>tr[y+1].v)
		return 1;
	else if(s[x]==s[y]&&tr[x+1].v==tr[y+1].v)
		return 0;
	else return -1;
}
```

做题的时候要注意需要修改这个，然后这个每个点的大小关系，我们可以像线段树一样，将中间的设为 $\frac{(l+r)}{2}$，然后左儿子的值的范围为 $[l,\frac{(l+r)}{2})$，右儿子则为 $(\frac{(l+r)}{2},r]$，然后每次在插入的时候可以计算，有时候用 double 似乎更保险一些。

但同时我们为了保证树高为 $\log$，我们还需要进行旋转，然后权值在旋转过后遍历一遍重新分配就可以了（不会证明，但期望是 $O(\log n)$ 的）。

所以插入操作如下：
```cpp
inline void pushup(int x){
	tr[x].s=tr[ls(x)].s+tr[rs(x)].s+1;
}
void dfs(int x,ll l,ll r){
	tr[x].v=l+r>>1;
	if(ls(x))dfs(ls(x),l,tr[x].v-1);
	if(rs(x))dfs(rs(x),tr[x].v+1,r);
}
inline void zig(int &x,ll l,ll r){
	int q=ls(x);
	ls(x)=rs(q);
	rs(q)=x;
	pushup(x),pushup(q);
	dfs(q,l,r);x=q;
}
inline void zag(int &x,ll l,ll r){
	int q=rs(x);
	rs(x)=ls(q);
	ls(q)=x;
	pushup(x),pushup(q);
	dfs(q,l,r);x=q;
}
void ins(int &x,int p,ll l,ll r){
	if(!x){
		tr[p].l=tr[p].r=0;
		tr[p].key=rand();
		tr[p].v=(l+r)/2;
		tr[p].s=1;
		x=p;
		return ;
	}
	if(chk(x,p)>0){
		ins(ls(x),p,l,tr[x].v-1);
		pushup(x);
		if(tr[x].key>tr[ls(x)].key)
			zig(x,l,r);
	}
	else{
		ins(rs(x),p,tr[x].v+1,r);
		pushup(x);
		if(tr[x].key>tr[rs(x)].key)
			zag(x,l,r);
	}
}
```

删除就是找到那个位置，然后删掉，把两个子树合并到一起，然后再重构一边值。由于是平衡树，所以合并可以用  fhq Treap 的方式来写。

```cpp
int merge(int x,int y){
	if(!x||!y)return x|y;
	if(tr[x].key<tr[y].key){
		rs(x)=merge(rs(x),y);
		pushup(x);
		return x;
	}
	else{
		ls(y)=merge(x,ls(y));
		pushup(y);
		return y;
	}
}
void del(int &x,int p,ll l,ll r){
	if(!x)return;
	if(chk(x,p)==0){
		x=merge(ls(x),rs(x));
		if(x) dfs(x,l,r);
		return;
	}
	if(chk(x,p)>0)
		del(ls(x),p,l,tr[x].v-1);
	else del(rs(x),p,tr[x].v+1,r);
	pushup(x);
}
```

## 本题的做法

首先这个是往后面加入字符，所以我们的比较函数应该要进行更改。

然后现在我们每个节点代表一个字符串翻转之后的每个后缀，也就是翻转过的原字符串前缀。那么我们现在只需要比较需要查找的是具有询问串后缀的前缀，由于满足条件的字符串前缀都是一样的，所以我们可以知道它们在后缀平衡树上的大小应该是连续的，那么我们就可以找到最大的那个的排名，再找到最小的那个的排名，就可以计算出这个询问串出现的次数了，我们可以查找 $s$ 后面拼接一个字典序极小的字符，或和字典序极大的字符，算出两个串的排名，这个在平衡树上是很好求导的，然后相减即可。

```cpp
#include<bits/stdc++.h>
#define ll long long  
#define ls(x) (tr[x].l)
#define rs(x) (tr[x].r)
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=8e5+5,base=999983,Mod=998244353;
const ll inf=1e16;
//char buf[(1<<21)+5],*p1,*p2;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void chmx(int &x,int y){(x<y)&&(x=y);}
inline void chmn(int &x,int y){(x>y)&&(x=y);}
inline void Add(int &x,int y){(x=x+y+Mod)%=Mod;}
inline int read(){
	int f=0,x=0;
	char ch=getchar();
	while(!isdigit(ch)){f|=(ch=='-');ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
	return f?-x:x;
}
void print(int n){
    if(n<0){
        putchar('-');
        n*=-1;
    }
    if(n>9) print(n/10);
    putchar(n%10+'0');
}
int n,m;
char s[N],op[11],t[N];
struct _Tree{
	ll v;
	int l,r,s,key;
};
struct SAT{
	_Tree tr[N];int rt;
	inline int chk(int x,int y){
		if(s[x]>s[y]||s[x]==s[y]&&tr[x-1].v>tr[y-1].v)
			return 1;
		else if(s[x]==s[y]&&tr[x-1].v==tr[y-1].v)
			return 0;
		else return -1;
	}
	inline void pushup(int x){
		tr[x].s=tr[ls(x)].s+tr[rs(x)].s+1;
	}
	void dfs(int x,ll l,ll r){
		tr[x].v=l+r>>1;
		if(ls(x))dfs(ls(x),l,tr[x].v-1);
		if(rs(x))dfs(rs(x),tr[x].v+1,r);
	}
	inline void zig(int &x,ll l,ll r){
		int q=ls(x);
		ls(x)=rs(q);
		rs(q)=x;
		pushup(x),pushup(q);
		dfs(q,l,r);x=q;
	}
	inline void zag(int &x,ll l,ll r){
		int q=rs(x);
		rs(x)=ls(q);
		ls(q)=x;
		pushup(x),pushup(q);
		dfs(q,l,r);x=q;
	}
int merge(int x,int y){
	if(!x||!y)return x|y;
	if(tr[x].key<tr[y].key){
		rs(x)=merge(rs(x),y);
		pushup(x);
		return x;
	}
	else{
		ls(y)=merge(x,ls(y));
		pushup(y);
		return y;
	}
}
	void ins(int &x,int p,ll l,ll r){
		if(!x){
			tr[p].l=tr[p].r=0;
			tr[p].key=rand();
			tr[p].v=(l+r)/2;
			tr[p].s=1;
			x=p;
			return ;
		}
		if(chk(x,p)>0){
			ins(ls(x),p,l,tr[x].v-1);
			pushup(x);
			if(tr[x].key>tr[ls(x)].key)
				zig(x,l,r);
		}
		else{
			ins(rs(x),p,tr[x].v+1,r);
			pushup(x);
			if(tr[x].key>tr[rs(x)].key)
				zag(x,l,r);
		}
	}
	void del(int &x,int p,ll l,ll r){
		if(!x)return;
		if(chk(x,p)==0){
			x=merge(ls(x),rs(x));
			if(x) dfs(x,l,r);
			return;
		}
		if(chk(x,p)>0)
			del(ls(x),p,l,tr[x].v-1);
		else del(rs(x),p,tr[x].v+1,r);
		pushup(x);
	}
	inline bool check(int x){
		for(int i=1,j=x;t[i];i++,j=j?j-1:0){
			if(t[i]<s[j]) return 1;
			if(t[i]>s[j]) return 0;
		}
	}
	int qry(int x){
		if(!x) return 0;
		if(check(x))
			return qry(ls(x));
		return qry(rs(x))+tr[ls(x)].s+1;
	}
}sat;
inline void gstr(char s[],int p){
    int len=strlen(s);
    For(i,0,len-1){
        p=(p*131+i)%len;
        swap(s[i],s[p]);
    }
}
signed main(){
//	freopen("P6164_1.in","r",stdin);
//	freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	srand(time(0));
	int Q=read();scanf("%s",s+1);
	int n=strlen(s+1);
	For(i,1,n)sat.ins(sat.rt,i,1,inf);
	int mask=0;
	while(Q--){
		scanf("%s",op);
        if(op[0]=='A'){
        	scanf("%s",t+1);
			gstr(t+1,mask);
			int len=strlen(t+1);
			For(i,1,len){
				s[++n]=t[i];
				sat.ins(sat.rt,n,1,inf);
			}
		}
        else if(op[0]=='D'){
        	int x=read();
        	Rof(i,n,n-x+1)
				sat.del(sat.rt,i,1,inf);
			n-=x;
		}
        else{
        	scanf("%s",t+1);
			gstr(t+1,mask);
			int len=strlen(t+1);
			reverse(t+1,t+len+1);
			t[len+1]='Z'+1;t[len+2]=0;
			int ans=sat.qry(sat.rt);
			t[len]--;
			ans-=sat.qry(sat.rt);
			mask^=ans;
			printf("%d\n",ans);
		}
	}
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}
```
