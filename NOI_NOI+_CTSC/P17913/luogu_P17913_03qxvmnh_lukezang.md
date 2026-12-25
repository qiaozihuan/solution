## 思路
本题粗略一看，感觉很简单，可再想想，又没有思路。
本题拿部分分相对容易，下面是一些部分分的思路。
### $m\le180$，50 pts
这是最显然的，在发现 3 次喷一排无法向前推进后，很自然的会想到 2 次喷一排可以向前推进，即 $m\le180$ 时只要每 3 排 2 次喷完并每排喷完后向前推进一排就可在 $\frac{n}{2}$ 次内做完。
### $m\le230$，60 pts
这部分分也不算难想，我们可以发现，若每次喷龙息时的 $k$ 个龙息排成 $x$ 行 $y$ 列，则当 $m\le(x\times3-1)\times(y\times3-1)$ 时可以成功喷完，那排成 5 行 6 列时就可以喷完 $m\le230$ 的情况，次数为 $\frac{nm}{17}$。这也是我比赛时打完的代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,t,ii,iii;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	t=n*m/3;
	if(n*m%3!=0)
		t++;
	cout<<t<<' '<<30<<endl;
	for(int i=1;i<=t;i++)
	{
		ii=(i-1)/17+2;iii=(i-1)%17*14+2;
		for(int j=0;j<6;j++)
			for(int k=0;k<5;k++)
			{
				cout<<min(ii+j*3,n)<<' '<<min(iii+k*3,m)<<'\n';
			}
	}
}
```
### $m\le273$，$t\le nm$，92 pts
赛后我想了一晚上，想出了 5 种以上 $t\le nm$ 的92分做法，就不赘述了，只讲最简单好想的一种。注意到 $k\le31$ 喷 3 次就是 93 个，而对 3 排喷 3 次只用 92 个，剩下 1 个放到下一排，注意是一排，那么下一轮喷的时候它正上面的一个就不需要了，可以放到它旁边，以此类推，次数是 $nm$ 次。
### 正解
将网格中小 $L$ 可能在的位置设为 0，不可能的设为 1，那么每个时刻结束时所有旁边是 0 的点都变成 0，我们不去构造方案，而是 31 个龙息喷 93 列，每个龙息覆盖到其所在 3 列中最低的为 0 的位置，就可以在 $\frac{nm}{3}$ 次内做完。注意在每个时刻结束时重新算一遍网格会超时，我们对每一列维护其中最低的为 0 的位置即可。
```cpp
#include<bits/stdc++.h>
using namespace std;
int a[300],gw[100],op=0,zz,n,m,t,x,y,e,z,f,xx;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	int g=(n+2)/3;
	t=(m*n-1)/3+1;
	cout<<t<<' '<<31<<'\n';
	x=2;
	for(int i=0;i<g;i++) gw[i+1]=x+i*3;
	if(gw[g]>n) gw[g]=n;
	x=1;
	a[0]=300;a[n+1]=300;
	for(int i=1;i<=t;i++)
	{
		xx=x;
		for(int j=0;j<31;j++)
		{
			if(op==1)
			{
				cout<<1<<' '<<1<<'\n';
				continue;
			}
			z=xx+j;
			if(z>g) z=(xx+j-1)%g+1;
			y=min(a[gw[z]-1],min(a[gw[z]],a[gw[z]+1]))+2;
			zz=z;
			while(y>m+1)
			{
				z++;
				xx++;
				if(z>g) z=1;
				if(zz==z)
				{
					op=1;
					y=1;
					break;
				}
				y=min(a[gw[z]-1],min(a[gw[z]],a[gw[z]+1]))+2;
			}
			while(y>m)
				y--;
			cout<<gw[z]<<' '<<y<<'\n';
			a[gw[z]-1]=max(a[gw[z]-1],y+1);
			a[gw[z]]=max(a[gw[z]],y+1);
			a[gw[z]+1]=max(a[gw[z]+1],y+1);
		}
		e=300;
		for(int i=1;i<=n;i++)
		{
			if(a[i]>=m) a[i]=300;
			f=a[i];
			a[i]=min(e,min(max(a[i]-1,0),a[i+1]));
			e=f;
		}
		x++;
		if(x>g) x=1;
	}
}
```
