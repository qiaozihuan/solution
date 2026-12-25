以后要记得根号分治题要调小阈值看另外一种方法跑的对不对。

这题想法挺简单的。

不难想到离线，把问题变成 $[1,R]$ 中询问形式，然后我们从左往右做，每次加入一个数字。

我们求出 $x\gets x\bmod M$，$y\gets y\bmod M$，然后考虑 $A_i$ 满足题目中的条件需要满足什么条件，不妨设 $x<y$（反过来你就整体减空白，交换 $x,y$ 就行）：

$$
[A_i+x,A_i+y]\subset [kM,kM+M)\ (k\in \Z)\\
\Rightarrow A_i\in [kM-x,kM+M-y)\ (k\in \Z)
$$

那么我们自然的想法是查询这样的一块值域中有多少数字，用值域分块单次插入可以做到 $\mathcal O(\sqrt n)$，单次查询可以做到 $\mathcal O(1)$，那么有多少个区间呢？大约是 $\dfrac N M$ 个，这个经典的形式让我们想到根号分治。

- $M>B$，直接查询所有区间的区间和，时间复杂度 $\mathcal  O(\dfrac N B)$。
- $M\leq B$，这个做法不太行了。
  - 容易想到 $A_i\bmod M$ 的取值只有 $M$ 个这么多，所以我们直接对于每一种取值统计答案。
  - 我们处理出当前的所有数字在所有 $M\leq B$ 的模数中所有余数的出现数量。
  - 时间复杂度是 $\mathcal O(B)$ 的。

$B=\sqrt n$，则时间复杂度是 $\mathcal O((n+q)\sqrt n)$ 的。

细节可以看看代码。

```cpp
#include<bits/stdc++.h>
#define pb push_back
using namespace std;
const int B=400;
const int N=1e5+5;
struct Query{int x,y,m,Id,k;};
vector<Query>Qr[N];
int n,m,A[N],S[B+5][B+5],Sum[B+5],Hav[B+5][B+5],Ans[N*5];
inline void Ins(int x)
{
	for(int i=x%B;i<B;i++)S[x/B][i]++;
	for(int i=x/B;i<=n/B;i++)Sum[i]++;
	for(int i=1;i<=B;i++)Hav[i][x%i]++;
}
inline int Qry(int x)
{
	if(x<=0)return 0;
	if(x>N-5)x=N-5;
	int Ans=0;
	if(x/B>0)Ans+=Sum[x/B-1];
	Ans+=S[x/B][x%B];
	return Ans;
}
inline int Qry(int L,int R){return Qry(R)-Qry(L-1);}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)scanf("%d",&A[i]);
	for(int i=1,l,r,x,y,M;i<=m;i++)
	{
		scanf("%d%d%d%d%d",&l,&r,&x,&y,&M);
		Qr[r].pb({x,y,M,i,1});
		Qr[l-1].pb({x,y,M,i,-1});
	}
	for(int i=1;i<=n;i++)
	{
		Ins(A[i]);
		for(Query t:Qr[i])
		{
			int M=t.m,x=t.x,y=t.y,Cnt=0;
			x%=M,y%=M;
			if(x==y)continue;
			if(M<=B)
			{
				for(int j=0;j<M;j++)
					if((j+x)%M<(j+y)%M)Cnt+=Hav[M][j];
			}
			else
			{
				int Flg=0;
				if(x>y)swap(x,y),Flg=1;
				for(int k=0;k*M-x<=N-5;k++)
					Cnt+=Qry(k*M-x,(k+1)*M-y-1);
				if(Flg)Cnt=i-Cnt;
			}
			Ans[t.Id]+=t.k*Cnt;
		}
	}
	for(int i=1;i<=m;i++)printf("%d\n",Ans[i]);
}
```
