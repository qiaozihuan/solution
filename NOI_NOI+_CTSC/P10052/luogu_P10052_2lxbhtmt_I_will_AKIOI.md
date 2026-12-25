省集 T1，状态设计十分巧妙，成功通过了。

考虑 dp，正常来说是把时间扔到状态里来求解答案，但是这里答案很小，而时间很大，因此反过来，设 $f_{i,0/1}$ 表示看了 $i$ 张幻灯片，在教室 $1/2$ 的时间最小值。转移就选择下一张幻灯片在当前教室看还是另一个教室看，具体的时间可以二分求解。

但是这样有个问题，考虑教室 $1$ 有一张永远放的幻灯片，那么按照前面的算法我们就会每看完教室 $2$ 的幻灯片后去教室 $1$ 刷数据，这样只能通过子任务 $3$，这是我们不想看到的。

因此在 dp 的状态里，我们再添加一维 $0/1$，现在 $f_{i,0/1,0/1}$ 表示看了 $i$ 张幻灯片，在教室 $1/2$，另一个教室在 $f_{i,j,k}$ 时刻放的幻灯片之前有没有看过，然后直接转移即可，需要的信息都可以二分求出，时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define N 300005
using namespace std;
int n,m,k,ans,a[N],b[N],c[N],d[N],f[N*2][2][2];
int nxt1(int x,bool id)//x 之后第一个包含 x 的位置
{
	int p;
	if(id==0)
	{
		p=upper_bound(b+1,b+n+1,x)-b;
		if(p<=n) return max(a[p],x);
		return 1e9;
	}
	p=upper_bound(d+1,d+m+1,x)-d;
	if(p<=m) return max(c[p],x);
	return 1e9;
}
int nxt2(int x,int id)//x 之后第一个包含 x 的区间，但是不能是自身
{
	int p;
	if(id==0)
	{
		p=upper_bound(b+1,b+n+1,x)-b;
		if(a[p]<=x&&x<b[p]) p++;
		if(p<=n) return a[p];
		return 1e9;
	}
	p=upper_bound(d+1,d+m+1,x)-d;
	if(c[p]<=x&&x<d[p]) p++;
	if(p<=m) return c[p];
	return 1e9;
}
int to(int x,int id)//x 时刻对应的区间位置
{
	if(id==0)
	{
		int p=upper_bound(b+1,b+n+1,x)-b;
		if(a[p]<=x&&x<b[p]) return p;
		return -1;
	}
	int p=upper_bound(d+1,d+m+1,x)-d;
	if(c[p]<=x&&x<d[p]) return p;
	return -1;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++) cin>>a[i]>>b[i];
	for(int i=1;i<=m;i++) cin>>c[i]>>d[i];
	sort(a+1,a+n+1),sort(b+1,b+n+1);
	sort(c+1,c+m+1),sort(d+1,d+m+1);
	for(int i=0;i<=n+m;i++) f[i][0][0]=f[i][0][1]=f[i][1][0]=f[i][1][1]=1e9;
	if(a[1]==0) f[1][0][0]=0;
	else f[0][0][0]=0;
	for(int i=0;i<=n+m;i++)
	{
		for(int j=0;j<=1;j++)
		{
			f[i+1][j][0]=min(f[i+1][j][0],nxt2(f[i][j][0],j));
			if(to(f[i][j][1],j^1)==to(nxt2(f[i][j][1],j),j^1)&&to(f[i][j][1],j^1)!=-1) f[i+1][j][1]=min(f[i+1][j][1],nxt2(f[i][j][1],j));
			else f[i+1][j][0]=min(f[i+1][j][0],nxt2(f[i][j][1],j));
			//不换教室
			
			if(to(f[i][j][0],j)!=to(nxt1(f[i][j][0]+k,j^1),j)) f[i+1][j^1][0]=min(f[i+1][j^1][0],nxt1(f[i][j][0]+k,j^1));
			else f[i+1][j^1][1]=min(f[i+1][j^1][1],nxt1(f[i][j][0]+k,j^1));
			
			if(to(f[i][j][1],j^1)!=to(nxt1(f[i][j][1]+k,j^1),j^1))
			{
				if(to(f[i][j][1],j)!=to(nxt1(f[i][j][1]+k,j^1),j)) f[i+1][j^1][0]=min(f[i+1][j^1][0],nxt1(f[i][j][1]+k,j^1));
				else f[i+1][j^1][1]=min(f[i+1][j^1][1],nxt1(f[i][j][1]+k,j^1));
			}
			// cout<<"[fuck] "<<i<<" "<<j<<" "<<f[i][j][0]<<" "<<f[i][j][1]<<endl;
		}
		// cout<<f[i][0]<<" "<<f[i][1]<<endl;
	}
	for(int i=0;i<=n+m;i++) if(f[i][0][0]<1e9||f[i][0][1]<1e9||f[i][1][0]<1e9||f[i][1][1]<1e9) ans=i;
	cout<<ans;
	return 0;
}
```
