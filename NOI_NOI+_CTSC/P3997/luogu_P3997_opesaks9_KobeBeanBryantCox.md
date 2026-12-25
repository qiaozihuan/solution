# P3997 [SHOI2013] 扇形面积并 题解

-------------

[题目传送门](https://www.luogu.com.cn/problem/P3997)。

如果接下来有看不懂的去找 AI 翻译吧。

此题甚牛而逼之！

-------------

## 题意

若有众扇形，求其面积至少为 $k$ 重覆盖者。

-------------

## 思路

不难察之，题欲吾辈求 $\sum r^2$，此依扇形面积之公式，易可得也。

初遇此题，即思以扫描线法秒之。

遂取扫描线术解之。

其法以半径为 $r$ 之扇形，于始边处增 $r$ 于数据结构，终边处减 $r$ 于结构。

每操作毕，乃行判断：若数据结构之大小 $n$ 大于等于 $k$，则取位次为 $(n−k+1)$ 者纳于答案。

诸操作皆可用平衡树维之。

故扇形者，于 $a_1$ 处增之，于 $a_2$ 处减之。

另有细则二：

其一，$-m$ 即作 $m$ 观；


其二，若 $a_1>a_2$，则析为两段：$[a_1,m+1]$ 与 $[- m+1,a_2]$ 之区间（即增 $a_1$、$-m+1$，减 $m+1$、$a_2$）。

事毕，O 而 K 之，吾用 fhq-treap 术成之。

--------------

## AC 代码

十载 OI 终成空，勿用 long long 愧对宗！

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
#define int long long
int in()
{
	int k=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
	return k*f;
}
void out(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else out(x/10),putchar(x%10+'0');
}
const int N=2e5+10;
struct fhq_treap
{
	struct node{int lc,rc,siz,val,rnk;}tr[N];
	#define lc(x) tr[x].lc
	#define rc(x) tr[x].rc
	void pushup(int x){tr[x].siz=tr[lc(x)].siz+tr[rc(x)].siz+1;}
	int root=0,cnt=0;
	int newnode(int v){tr[++cnt]={0,0,1,v,rand()};return cnt;}
	void split(int k,int &x,int &y,int v)
	{
		if(!k)return x=y=0,void();
		if(tr[k].val<=v)x=k,split(rc(x),rc(x),y,v);
		else y=k,split(lc(y),x,lc(y),v);
		pushup(k);
	}
	int merge(int x,int y)
	{
		if(!x||!y)return x|y;
		if(tr[x].rnk<tr[y].rnk){rc(x)=merge(rc(x),y),pushup(x);return x;}
		else {lc(y)=merge(x,lc(y)),pushup(y);return y;}
	}
	void insert(int &k,int v)
	{
		int x,y;split(k,x,y,v);
		k=merge(merge(x,newnode(v)),y);
	}
	void erase(int &k,int v)
	{
		int x,y,z;split(k,x,y,v),split(x,x,z,v-1);
		z=merge(lc(z),rc(z)),k=merge(merge(x,z),y);
	}
	int kth(int k,int a)
	{
		if(tr[lc(k)].siz+1==a)return tr[k].val*tr[k].val;
		if(tr[lc(k)].siz>=a)return kth(lc(k),a);
		else return kth(rc(k),a-tr[lc(k)].siz-1);
	}
}T;
struct qwq
{
	int t,r;bool tag;
	bool operator<(const qwq &a)const{return t<a.t;}
};vector<qwq>ovo;
vector<int>$;
signed main()
{
	int n=in(),m=in(),k=in();
	for(int i=1;i<=n;i++)
	{
		int r=in(),a1=in(),a2=in(),tmp=0;
		int aa1=a1,aa2=a2;
		if(a1==-m)a1=m;if(a2==-m)a2=m;
		if(a1>a2)tmp=a1,a1=-m+1;
		else if(a1==a2&&a1==m&&aa1<aa2)tmp=a1,a1=-m+1;
		ovo.push_back({a1,r,1}),ovo.push_back({a2,r,0});
		$.push_back(a1),$.push_back(a2);
		if(!tmp)continue;
		ovo.push_back({tmp,r,1}),ovo.push_back({m+1,r,0});
		$.push_back(tmp),$.push_back(m+1);
	}
	sort(ovo.begin(),ovo.end());
	sort($.begin(),$.end()),$.erase(unique($.begin(),$.end()),$.end());
	int i=0,ans=0,las=$[0]-1;
	for(int v:$)
	{
		if(T.tr[T.root].siz>=k)ans+=T.kth(T.root,T.tr[T.root].siz-k+1)*(v-las);
		for(;i<ovo.size()&&ovo[i].t==v;i++)
			if(ovo[i].tag)T.insert(T.root,ovo[i].r);
			else T.erase(T.root,ovo[i].r);
		las=v;
	}
	out(ans);
	return 0;
}
```

--------------

## 后记

吾有数据如下：

```text
1 8 1
1 8 8
```

未知当输 $0$ 抑或 $16$，题未明言，总归，吾之代码得 $0$。

然迄于 2025-03-14，现存首篇题解得 $15$，此必误也，宜改之或撤之！

所述有误或不明者，欢迎评之或私之。

~~另，此文言语实乃戏谑之作，不喜者轻咎。~~

宜降蓝。
