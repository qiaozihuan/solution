容易想到网格是由边组成的，所以删边相当于连网格，于是维护并查集即可。

然后就发现样例全部输出 ``TAK``。

这是因为网格外还有一片空白，这一段要特判，全部赋为 ``0`` 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,k,x,y,x2,y2,f[4000010],ans;
char c,c2;
int tp(int x,int y)
{
	if(x==0||y==0||x==n||y==n)return 0;
	else return x*1500+y; 
}
int find(int x)
{
	if(f[x]==x)return x;
	else return f[x]=find(f[x]);
}
void merge(int x,int y,int x2,int y2)
{
	int a=find(tp(x,y)),b=find(tp(x2,y2));
	if(a!=b)f[a]=b,ans=0;
	else ans=1;
}
signed main()
{
	cin>>n>>k;
	for(int i=0;i<=4000000;i++)f[i]=i;
	for(int i=1;i<=k;i++)
	{
		if(!ans)cin>>x>>y>>c>>x2>>y2>>c2;
		else cin>>x2>>y2>>c2>>x>>y>>c;
		if(c=='N')merge(x,y,x-1,y);
		else merge(x,y,x,y-1);
		if(ans)cout<<"NIE\n";
		else cout<<"TAK\n";
	}
	return 0;
}
```
