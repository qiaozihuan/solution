好题啊。

题意是把四位基因离散化之后形成 $2\times n$ 个集合，配对交集 $|A\cap B|= \dfrac{L}{2}$ 的集合，保证匹配唯一且存在。

-------------

首先考虑暴力怎么判定，应该是枚举两个集合求交集，复杂度是 $O(n^2L)$，正常实现可以得到 $50$ 分。

数据是随机的，那么需要寻找一个能够 **区分出出一半重合/几乎没有交** 的哈希方式，那么传统带权哈希是不行的，因为任何元素都会对集合产生影响。

那么考虑随机赋权，求集合映射后 $\max$，至少有 $\dfrac{1}{4}$ 的概率两个配对集合的最大值相同（交集在两边都取到最大值）；而不配对的由于交集很小，大约只有 $\dfrac{1}{L}$ 的机会取到相同最大值。

这样做多轮直到所有点都匹配为止。

保险起见可以双哈希，但是~~实测单哈希仿佛能过~~。

map 太烂了，写了哈希表。

```cpp
#include <cstdio>
#include <algorithm>
#include <cstring>
#include <string>
#include <iostream>
#include <vector>
#include <random>
#include <queue>
#include <cassert>
#include <ctime>

using namespace std;

#define PII pair<int,int>
#define x first
#define y second
#define For(i, l, r) for(int i = l; i <= r; i ++)
#define Rep(i, l, r) for(int i = l; i >= r; i --)

bool START;

void in(int &x)
{
	char c = getchar(); int op = 1;
	while(c > '9' || c < '0') op *= (c == '-' ? -1 : 1), c = getchar();
	for(x = 0; c >= '0' && c <= '9'; c = getchar()) x = x * 10 + c - '0'; x *= op;
}

const int N=17000*2,M=135;

int n,m,L;
int a[N][M],idx,ton[N],k1[N],k2[N];
char ch[N*M*4];
int mc[N];

void Try(int i,int j)
{
	if(mc[i]||mc[j])return ;
	int res=0;
	For(k,1,L)ton[a[i][k]]++;
	For(k,1,L)if(ton[a[j][k]])ton[a[j][k]]--,res++;
	For(k,1,L)ton[a[i][k]]=0;
	if(res==L/2){mc[i]=j;mc[j]=i;}
}
mt19937 seed(time(0));
struct node
{
	int id,x,y;
}p[N];
bool operator<(node a,node b){return a.x==b.x?a.y<b.y:a.x<b.x;}

	const int P=1e6+7,MM=4e6+50;
struct Map
{
	int h[P+5],to[MM],nxt[MM],idx,val[MM];
	int count(int x)
	{
		int u=(x+(x^(x<<13)^(x>>8)))%P;if(u<0)u=(u+P)%P;
		for(int i=h[u];i;i=nxt[i])if(to[i]==x)return 1;
		return 0;
	}
	int find(int x)
	{
		int u=(x+(x^(x<<13)^(x>>8)))%P;if(u<0)u=(u+P)%P;
		for(int i=h[u];i;i=nxt[i])if(to[i]==x)return val[i];
		return 0;
	}
	void ins(int x,int y)
	{
		int u=(x+(x^(x<<13)^(x>>8)))%P;if(u<0)u=(u+P)%P;
		idx++;to[idx]=x;nxt[idx]=h[u];val[idx]=y;h[u]=idx;
	}
}mp;

bool ENDPOS = 0;
int main()
{
	in(n);in(m);in(L);scanf("%s",ch+1);
	int ui=0;
	For(i,1,n*2)
	{
		For(j,1,L)
		{
			int x=0;
			For(k,ui+1,ui+4)
			{
				x=x*131+ch[k];
			}
			if(!mp.count(x))mp.ins(x,++idx);
			x=mp.find(x);
			ui+=4;
			a[i][j]=x;
		}
	}
	For(i,1,idx)k1[i]=k2[i]=i;
	while(1)
	{
		shuffle(k1+1,k1+idx+1,seed);shuffle(k2+1,k2+idx+1,seed);
		int cnt=0;
		For(i,1,n*2)if(!mc[i])
		{
			int mx=0,my=0;
			For(j,1,L)mx=max(mx,k1[a[i][j]]),my=max(my,k1[a[i][j]]);
			p[++cnt]={i,mx,my};
		}
		if(cnt<1)break;
		sort(p+1,p+cnt+1);
		For(i,1,cnt-1)if(p[i].x==p[i+1].x&&p[i].y==p[i+1].y)
		{
			int j=i+1;
			while(j<=cnt&&p[i].x==p[j].x&&p[i].y==p[j].y)
			{
				Try(p[i].id,p[j].id),j++;
				if(mc[p[i].id])break;
			}
		}
	}
	For(i,1,n*2)printf("%d\n", mc[i]);
	cerr << "Memory = " << (&ENDPOS - &START) * 1.0 / 1024 / 1024 << " Mib" << endl;
	return 0;
}
```
