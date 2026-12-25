DS 超级大水题，但是我没看清数据范围 RE 了两次。

题目让我们维护一个矩阵，每一列为一个单位。

数据规模 $10^4\times10^2\times$ 大常数。

我的做法就是对于每一列暴力 pushup，然后码一个 fhq-treap 的模板。

```cpp
#define lc ch[x][0]
#define rc ch[x][1]
int pushup(int x){
	siz[x]=siz[lc]+siz[rc]+1;
	for(int i=1;i<=m;i++)sum[x][i]=sum[lc][i]+sum[rc][i]+val[x][i];
	return x;
}
```
然后新节点的建立也有点不一样，观察到新节点的输入格式相似，我们可以直接写一个函数，大大减少码量。

$I x$ 操作就是把 $x$ 前面的段 `split` 出来，然后 `merge` 上一个 `newnode`。

$D x$ 操作就是单独分离出 $x$，然后合并的时候忽略 $x$。

$QA$ 这个操作直接输出 $t.siz[rt]$ 即树节点个数。

$QS$ $l,r$ 这个把 $[l,r]$ 分离出来，然后循环 $m$ 次输出答案即可。
```cpp
int newnode(){
	int x=++tot;
	int k;
	scanf("%d",&k);
	for(int i=1;i<=k;i++){
		int a,b;
		scanf("%d%d",&a,&b);
		a++;
		val[x][a]=sum[x][a]=b;
	}
	siz[x]=1;rnd[x]=_rand();
	return x;
}
```
完整代码，别忘记加上 "end"：
```cpp
#include<cstdio>
#include<algorithm>
#define N 5145
using namespace std;
int seed,md=19260817;
void _srand(int x){seed=x;}
int _rand(){seed=((seed*7)%md+13)%md;return seed;}
int n,m,q,rt;
struct fhqtreap{
	int ch[N][2],siz[N],rnd[N],tot;
	int val[N][205],sum[N][205];
	#define lc ch[x][0]
	#define rc ch[x][1]
	int pushup(int x){
		siz[x]=siz[lc]+siz[rc]+1;
		for(int i=1;i<=m;i++)sum[x][i]=sum[lc][i]+sum[rc][i]+val[x][i];
		return x;
	}
	void split(int p,int k,int &x,int &y){
		if(!p)return void(x=y=0);
		if(siz[ch[p][0]]<k)split(ch[x=p][1],k-siz[ch[p][0]]-1,ch[p][1],y);
		else split(ch[y=p][0],k,x,ch[p][0]);
		pushup(p);
	}
	int merge(int x,int y){
		if(!x||!y)return x+y;
		if(rnd[x]<rnd[y]){rc=merge(rc,y);return pushup(x);}
		else{ch[y][0]=merge(x,ch[y][0]);return pushup(y);}
	}
	int newnode(){
		int x=++tot;
		int k;
		scanf("%d",&k);
		for(int i=1;i<=k;i++){
			int a,b;
			scanf("%d%d",&a,&b);
			a++;
			val[x][a]=sum[x][a]=b;
		}
		siz[x]=1;rnd[x]=_rand();
		return x;
	}
}t;
signed main(){
	_srand(114514);
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)rt=t.merge(rt,t.newnode());
	scanf("%d",&q);
	while(q--){
		char s[10];
		int l,r,x;
		scanf("%s",s);
		if(s[0]=='I'){
			scanf("%d",&x);
			int a,b;
			t.split(rt,x,a,b);
			rt=t.merge(a,t.merge(t.newnode(),b));
		}else if(s[0]=='D'){
			scanf("%d",&x);
			int a,b,c;
			t.split(rt,x-1,a,b);
			t.split(b,1,b,c);
			rt=t.merge(a,c);
		}else if(s[0]=='Q'&&s[1]=='S'){
			scanf("%d%d",&l,&r);
			int a,b,c;
			t.split(rt,r,a,b);
			t.split(a,l-1,a,c);
			for(int i=1;i<=m;i++)printf("%d ",t.sum[c][i]);
			puts("");
			rt=t.merge(a,t.merge(c,b));
		}else if(s[0]=='Q'&&s[1]=='A')printf("%d\n",t.siz[rt]);
	}
	puts("end");
	return 0;
}
```
