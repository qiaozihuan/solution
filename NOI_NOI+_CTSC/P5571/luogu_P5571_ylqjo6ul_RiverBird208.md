# P5571 [CmdOI2019] 高塔与晶石 题解
## Subtask $1$
直接 `nth_element`。
## Subtask $2,3$
每次只存最大的 $k$ 个三角形的面积。
## Subtask $4$
我们发现，每个三角形的面积不会超过 $10^{12}$。考虑分块。

按块长为 $L=10^6$ 分块，记录每一块的答案。确定答案在哪一个块中。再统计答案所在的块中的每种面积的个数，就可以求出答案了。

时间复杂度：$\Theta(n^3+L)$。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5,L=1e6;
struct point{
	int x,y;
}p[805];
int area(point a,point b,point c){return abs(a.x*(b.y-c.y)+b.x*(c.y-a.y)+c.x*(a.y-b.y));}
int n,k,c[N];
signed main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>p[i].x>>p[i].y;
	for(int i=3;i<=n;i++)
		for(int j=2;j<i;j++)
			for(int k=1;k<j;k++){
				int t=area(p[i],p[j],p[k]);
				c[t/L]++;
			}
	int g=0,cnt=0;
	while(1){
		cnt+=c[g];
		if(cnt>=k)break;
		g++;
	}
	cnt-=c[g];
	memset(c,0,sizeof c);
	for(int i=3;i<=n;i++)
		for(int j=2;j<i;j++)
			for(int k=1;k<j;k++){
				int t=area(p[i],p[j],p[k]);
				if(t>=g*L&&t<g*L+L)c[t-g*L]++;
			}
	int f=0,sum=0;
	while(1){
		sum+=c[f];
		if(sum+cnt>=k)break;
		f++;
	}
	cout<<g*L+f;
	return 0;
}
```
