调了一上午随机化也是神人了。

现在来看看正解。

首先如果所有数字异或和不为 $0$ 肯定是输输输。

然后接下来我们思考如果数字异或和为 $0$，我们咋样会输呢？显然是所有数字都一样了。

仔细思考我们发现可以通过构造，保证在我们的操作过程中永远有数字不一样就行了。

因此，我们可以一直找合法的操作，如果操作之后所有颜色都会变得一样我们就不选，否则就选，我的做法是随机选边，不过直接选前面的也是对的，这样本质上就跟隔壁的 $\mathcal O(n)$ 一致了。

不难发现会让所有颜色变得一样的边最多之后一条，于是做完了。

事实上跑一轮就可以确定有无解了，但是我一开始只想着随机化卡时所以没想啥。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pII pair<int,int>
#define Fi first
#define Se second
#define pb push_back
const int N=2e5+5;
const int Inf=1e9;
int n,A[N],C[N],Nxt[N],Lst[N],Vis[N];
mt19937 Rnd(time(0));
struct Line
{
	int P,X,Y;
	bool operator<(const Line&A)const{return P<A.P;}
};
inline bool Work()
{
	int Cnt[4]={0,0,0,0};
	priority_queue<pII>Q;
	for(int i=0;i<n;i++)Vis[i]=0,C[i]=A[i],Nxt[i]=i+1,Lst[i]=i-1;
	Nxt[n-1]=0,Lst[0]=n-1;
	for(int i=0;i<n;i++)
	{
		C[i]=A[i],Cnt[C[i]]++;
		if(C[i]!=C[Nxt[i]])Q.push({Rnd(),i});
	}
	vector<Line>Ans;
	for(int i=1;i<=n-3;i++)
	{
		if(Q.empty())return false;
		int x=Q.top().Se;Q.pop();
		int P=-1;
		while(!Q.empty()&&(C[x]==C[Nxt[x]]||Vis[x]||(Cnt[C[x]]==1&&Cnt[C[Nxt[x]]]==1)))
		{
			if(Cnt[C[x]]==1&&Cnt[C[Nxt[x]]]==1)P=x;
			x=Q.top().Se;
			Q.pop();
		}
		if(Q.empty())return false;
		Ans.pb({C[x]^C[Nxt[x]],x,Nxt[Nxt[x]]});
		Vis[Nxt[x]]=1;
		Cnt[C[x]]--,Cnt[C[Nxt[x]]]--;
		C[x]=C[x]^C[Nxt[x]],Nxt[x]=Nxt[Nxt[x]],Lst[Nxt[x]]=x;
		Cnt[C[x]]++;
		if(C[x]!=C[Nxt[x]])Q.push({Rnd(),x});
		if(C[Lst[x]!=C[x]])Q.push({Rnd(),Lst[x]});
		if(P!=-1)Q.push({Rnd(),P});
	}
	puts("DA");
	for(Line i:Ans)
	{
		printf("%d %d %d\n",i.X+1,i.Y+1,i.P);
	}
	return true;
}
int main()
{
	scanf("%d",&n);
	int Sum=0;
	for(int i=0;i<n;i++)
	{
		scanf("%1d",&A[i]);
		Sum^=A[i];
	}
	if(Sum)return puts("NE"),0;
	while(clock()<1.8*CLOCKS_PER_SEC)
	{
		if(Work())return 0;
	}
	puts("NE");
}
```
