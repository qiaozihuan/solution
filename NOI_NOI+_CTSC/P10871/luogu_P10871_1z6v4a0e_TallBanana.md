上界：$n$ 是奇数可以填满，$n$ 是偶数可以填到 $n^2-2$。  
上界的证明其他题解都已经说明了，这里不再赘述。

由于我没有脑子不会做构造题，怎么办呢？  
打开讨论区的[可视化工具](https://molmin.github.io/image/2025/04/14/Kraljice.html)手玩发现，其实很多时候你随便填都是可以填满的，但是随便填好像不太好维护哪里可以填。

发现按照行从上往下尽量填好像是可以填完的，那么我们用两个 set 维护一行的可填状态，每次找到最靠上的最左侧的填。  
但是发现如果到最后两行有问题，你如果先把倒数第二行填完了那么最后一行就无解了。我们考虑按照还没填的格子的数量从大往小填。  
然后又发现当 $n$ 较大的时候倒数第三行填右侧的格子的时候会消耗倒数第二行左侧的格子，这时候我们让倒数第二行的取值从右往左开始取就好了。  

$n$ 是偶数的时候空出 $(1,n)$ 和 $(2,1)$。

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const LL N=1024+10;
LL n;
bool f[N],g[N],vis[N][N],a[N*2],b[N*2];
struct DS
{
	set<LL> A,B;
	LL lqs;
	void init(LL x)
	{
		lqs=x;
		A.clear(),B.clear();
		for(int i=1;i<=n;i++)
		{
			if(n%2==0)
			{
				if(x==n&&i==1) continue;
				if(x==n-1&&i==n) continue;
			}
			if(f[x]^g[i]^a[x+i]^b[x-i+n]) B.insert(i);
			else A.insert(i);
		}
	}
	void upd(LL x)
	{
		auto t=A.find(x);
		if(t==A.end())
		{
			t=B.find(x);
			if(t!=B.end()) B.erase(t),A.insert(x);
		}
		else A.erase(t),B.insert(x);
	}
	void rev() { swap(A,B); }
	LL query()
	{
		if(A.empty()) return 0;
		if(lqs==n-2&&n%2==0&&n>6) return *prev(A.end());
		return *A.begin();
	}
	void del(LL x) { A.erase(x); }
	void ins(LL x)
	{
		if(n%2==0)
		{
			if(lqs==n&&x==1) return;
			if(lqs==n-1&&x==n) return;
		}
		if(x&&x<=n) A.insert(x);
	}
}u,v;
int main()
{
	scanf("%lld",&n);
	if(n==2) return !printf("1\n1 1\n");
	if(n==3) return !printf("9\n2 3\n3 1\n2 2\n1 1\n3 3\n3 2\n1 2\n1 3\n2 1\n");
//	if(n==5) return !printf("25\n1 1\n2 3\n1 2\n1 5\n1 3\n2 2\n2 1\n2 5\n1 4\n3 1\n3 2\n3 4\n2 4\n4 1\n4 4\n3 5\n4 2\n3 3\n4 3\n5 1\n5 4\n5 2\n5 5\n5 3\n4 5\n");
	if(n&1) printf("%lld\n",n*n);
	else printf("%lld\n",n*n-2);
	LL x=1,y=1,cnt=n*n-(n%2==0?2:0);
	LL zxz=1;
	u.init(1),v.init(2);
	while(cnt--)
	{
		if(x==zxz) u.del(y),u.rev(),v.upd(y),v.upd(y-1),v.upd(y+1);
		else v.del(y),v.rev(),u.upd(y),u.upd(y-1),u.upd(y+1);
		if(u.A.size()+v.A.size()==0&&u.B.size()>0||u.A.size()+u.B.size()==0&&zxz==n-1&&v.A.size()+v.B.size()>0)
		{
			if(x==zxz)
			{
				u.rev(),u.ins(y),v.upd(y),v.upd(y-1),v.upd(y+1);
				x=zxz+1,y=v.query();
				v.del(y),v.rev(),u.upd(y),u.upd(y-1),u.upd(y+1);
			}
			else
			{
				v.rev(),v.ins(y),u.upd(y),u.upd(y-1),u.upd(y+1);
				x=zxz,y=u.query();
				u.del(y),u.rev(),v.upd(y),v.upd(y-1),v.upd(y+1);
			}
		}
		vis[x][y]=1;
		f[x]^=1,g[y]^=1,a[x+y]^=1,b[x-y+n]^=1;
		printf("%lld %lld\n",x,y);
		
		if(u.A.size()+u.B.size()==0) zxz++,swap(u,v),v.init(zxz+1);
		LL z=u.query();
		if(!z) z=v.query(),x=zxz+1,y=z;
		else x=zxz,y=z;
		if(zxz==n-1)
		{
			if(x==zxz&&(z=v.query())&&u.A.size()+u.B.size()<v.A.size()+v.B.size()) x=zxz+1,y=z;
		}
	}
	return 0;
}
```
::::
