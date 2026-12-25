提供一个 1log 的在线做法。

直接树剖+线段树维护同色段复杂度是 $O(n+m\log^2 n)$ 的，可以考虑直接改成全局平衡二叉树，每次在重链上区间赋值前先平衡树二分出所有同色段的断点。单次链赋值复杂度为 $O(\log n)$，然后删除已有同色段复杂度跟加入他的复杂度是一样的，算上建树总时间复杂度 $O((n+m)\log n)$，空间 $O(n)$。

关于建树如何变成线性，可以先把树按 $\log n$ 为块长分块，散块暴力、整块用全局平衡二叉树维护即可。下面给个参考代码，但建树写的还是 $O(n \log n)$ 的：

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef pair<int,int> pr;

const int MAXN=1e6;

int Read()
{
	char c;
	while(!isdigit(c=getchar()));
	int res=c-'0';
	while(isdigit(c=getchar())) res=res*10+c-'0';
	return res;
}
void Print(int x)
{
	if(x<10) {putchar('0'+x);return;}
	int y=x/10; Print(y),putchar('0'+x-y*10);
}

int n,m,p[MAXN+5];
int Size[MAXN+5],INV[MAXN+5],Mson[MAXN+5],Head[MAXN+5],Tail;
int Lson[MAXN+5],Rson[MAXN+5],fa[MAXN+5];
pr col[MAXN+5],tag[MAXN+5]; int sum[MAXN+5];

void Change(int now,pr v) {col[now]=tag[now]=v,sum[now]=v.first;}
void PushDown(int now)
{
	if(!tag[now].first) return;
	if(Lson[now]) Change(Lson[now],tag[now]);
	if(Rson[now]) Change(Rson[now],tag[now]);
	tag[now].first=0;
}
void PushUp(int now)
{
	sum[now]=col[now].first;
	if(Lson[now] && sum[now]!=sum[Lson[now]]) {sum[now]=-1;return;}
	if(Rson[now] && sum[now]!=sum[Rson[now]]) {sum[now]=-1;return;}
}

int Build(int L,int R)
{
	int lim=(Size[INV[L]]-Size[INV[R+1]]+1)>>1,mid=L;
	while(Size[INV[L]]-Size[INV[mid+1]]<lim) ++mid;
	int now=INV[mid];
	if(L<mid) fa[Lson[now]=Build(L,mid-1)]=now;
	if(mid<R) fa[Rson[now]=Build(mid+1,R)]=now;
	return now;
}

int stk[MAXN+5];
void Get(int x)
{
	for(;x;x=fa[x]) stk[++Tail]=x;
	while(Tail) PushDown(stk[Tail--]);
}
void Update(int x) {for(;x;x=fa[x]) PushUp(x);}
void Modify(int x,int c,int z)
{
	while(x)
	{
		Get(x);
		int tmp=col[x].first,y=x; bool t=1;
		while(y)
			if(t)
			{
				if(col[y].first==tmp) {if(c!=tmp) col[y]={c,z};}
				else {y*=-1;break;}
				if(Lson[y])
				{
					if(sum[Lson[y]]==tmp) {if(c!=tmp) Change(Lson[y],{c,z});}
					else {y=Lson[y];break;}
				}
				t=(Rson[fa[y]]==y),y=fa[y];
			}
			else t=(Rson[fa[y]]==y),y=fa[y];
		Update(x);
		if(!y) {x=p[Head[x]];continue;}
		if(y<0) {x=-y;continue;}
		while(1)
		{
			PushDown(y);
			if(Rson[y])
			{
				if(sum[Rson[y]]==tmp) {if(c!=tmp) Change(Rson[y],{c,z});}
				else {y=Rson[y];continue;}
			}
			if(col[y].first==tmp) {if(c!=tmp) col[y]={c,z};}
			else break;
			y=Lson[y];
		}
		Update(x=y);
	}
}

int main()
{
	n=Read(),m=Read();
	for(int i=2;i<=n;i++) p[i]=Read();
	for(int i=n;i>1;i--) ++Size[i],Size[p[i]]+=Size[i];
	++Size[1];
	for(int i=2;i<=n;i++) if(Size[i]>Size[Mson[p[i]]]) Mson[p[i]]=i;
	for(int i=1;i<=n;i++)
		if(Mson[p[i]]!=i)
		{
			int L=Tail+1;
			for(int j=i;j;j=Mson[j]) INV[++Tail]=j,Head[j]=i;
			Build(L,Tail);
		}
	Tail=0;
	for(int i=1,opt,x;i<=m;i++)
	{
		opt=Read(),x=Read();
		if(opt==1) Modify(x,Read(),i);
		else Get(x),Print(col[x].first),putchar(' '),Print(col[x].second),putchar('\n');
	}
	return 0;
}
```
