考虑扫描线，在每个相同的 $x$ 下，对于每个 $m$ 的倍数，算出被覆盖那么多次的点数。发现这么做复杂度至少是 $O(\frac{n^2}{m})$ 了，我们大概要以某种方式使查询 $O(1)$，是不是基本上只有分块了？

修改是区间加一减一，整块打偏移量标记，散块暴力；但是查询的时候就不能每块维护个桶暴力遍历所有 $m$ 的倍数了，否则复杂度会爆，不过我们只要精准地找出哪些 $m$ 的倍数在这个块内出现次数不为 $0$，那些没出现的 $m$ 的倍数不去遍历，复杂度就是 $O(n(\frac{n}{m}+\sqrt n))$ 的了，证明：考虑只提取出那些是 $m$ 的倍数的位置，然后相同值看成一段，段数一定不超过 $\frac{2n}{m}$，因为相邻位置差的绝对值之和不超过 $2n$，跳到下一段至少需要 $m$ 的差值。

设偏移量为 $+\Delta$，那么所有实际上是 $m$ 的倍数的位置就是那些块内存的值模 $m$ 与 $-\Delta$ 同余的位置。直接对每个余数开 vector 常数太大了，可以考虑每个位置维护指针，指向下一个余数跟我相同但值不同的位置，以及跳到下一个位置会经过多少值跟我相同的位置，最后开个桶记录每个余数下的第一个位置是哪里。直接在线这么做空间是 $O(n\sqrt n)$ 的，离线下来对每个块分别做就能空间线性了。

需要一小点卡常与调块长，参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef pair<int,int> pr;

const int MAXN=3e5,S=300;

int Read()
{
	char c;
	while(!isdigit(c=getchar()));
	int res=c-'0';
	while(isdigit(c=getchar())) res=res*10+c-'0';
	return res;
}
void Print(ll x)
{
	if(x<10) {putchar('0'+x);return;}
	ll y=x/10; Print(y),putchar('0'+x-y*10);
}

int n,m,A[MAXN+5],B[MAXN+5];
struct msg{int t,l,r,v;};vector<msg> ope[MAXN+5];
vector<pr> plu[MAXN+5];
ll ans[MAXN+5];
int buc[MAXN+5],nxt[MAXN+5],step[MAXN+5];
int d[MAXN+5],dm[MAXN+5];

int main()
{
	A[0]=-1;
	n=Read(),m=Read();
	for(int i=1;i<=n;i++)
	{
		int L=Read(),R=Read(),D=Read(),U=Read()-1;
		int lb=(D-1)/S+1,rb=(U-1)/S+1;
		if(lb==rb) ope[lb].push_back(msg{L,D,U,1}),ope[lb].push_back(msg{R,D,U,-1});
		else
		{
			int lr=lb*S,rl=(rb-1)*S+1;
			ope[lb].push_back(msg{L,D,lr,1}),ope[lb].push_back(msg{R,D,lr,-1});
			plu[lb+1].push_back(make_pair(L,1)),plu[lb+1].push_back(make_pair(R,-1));
			plu[rb].push_back(make_pair(L,-1)),plu[rb].push_back(make_pair(R,1));
			ope[rb].push_back(msg{L,rl,U,1}),ope[rb].push_back(msg{R,rl,U,-1});
		}
	}
	for(int i=1,L=1,R;L<=n;i++,L=R+1)
	{
		R=min(n,L+S-1);
		sort(ope[i].begin(),ope[i].end(),[](msg a,msg b) {return a.t<b.t;});
		for(pr j : plu[i])
		{
			d[j.first]+=j.second;
			dm[j.first]+=j.second;
			dm[j.first]+=((dm[j.first]<0)-(dm[j.first]>=m))*m;
		}
		int tag=0,tm=0;
		buc[0]=L,nxt[L]=0,step[L]=R-L+1;
		for(int j=1,k=0;j<=n;j++)
		{
			tag+=d[j],tm+=dm[j],tm-=(tm>=m)*m;
			while(k<ope[i].size() && ope[i][k].t==j)
			{
				for(int o=L;o<=R;o++) buc[B[o]]=0;
				for(int o=ope[i][k].l;o<=ope[i][k].r;o++)
				{
					A[o]+=ope[i][k].v;
					B[o]+=ope[i][k].v;
					B[o]+=((B[o]<0)-(B[o]>=m))*m;
				}
				for(int o=R;o>=L;o--)
				{
					int x=buc[B[o]];
					if(A[o]==A[x]) nxt[o]=nxt[x],step[o]=step[x]+1;
					else nxt[o]=x,step[o]=1;
					buc[B[o]]=o;
				}
				++k;
			}
			buc[m]=buc[0];
			for(int o=buc[m-tm];o;o=nxt[o]) ans[A[o]+tag]+=step[o];
		}
		for(int j=L;j<=R;j++) buc[B[j]]=0;
	}
	for(int i=m;i<=n;i+=m) Print(ans[i]),putchar('\n');
	return 0;
}
```
