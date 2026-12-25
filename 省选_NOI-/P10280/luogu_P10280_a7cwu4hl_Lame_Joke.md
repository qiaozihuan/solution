- ### 大体思路

这道题是一个贪心的思想，我们可以在当前点需要换时尽可能地与当前点距离远的，并且有需要与当前点换的交换，这里可以暴力枚举前 $K$ 个，可这样会很慢，所以建议用一个队列存需要换的点。我们发现有时前面的点还没处理完，但是到下一个点时就处理不了了，我们就不能管贪不贪心了，把下一个点就处理不了的直接换到前面，所以不难想到用两个数组分别储存每个点前面有多少个未交换的点。

- ### 具体实现

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,k,a[1000005],b[1000005],x[1000005],y[1000005],nx[1000005],st=1,ny[1000005],st1=1;
int ctx,cty;
int main()
{
	scanf("%d%d",&n,&k);
	for(int i=1;i<=n;i++) while(a[i]!='0'&&a[i]!='1') a[i]=getchar();
	for(int i=1;i<=n;i++) while(b[i]!='0'&&b[i]!='1') b[i]=getchar();
	long long ans=0;
	for(int i=1;i<=n;i++)
	{
		while(nx[st]<i-k&&st<=ctx) st++;
		while(ny[st1]<i-k&&st1<=cty) st1++;  //判断队列队首是否可用 
		if(a[i]!=b[i])
		{
			if(a[i]=='1')
			{
				y[i]++;                      //当前点要换 
				ny[++cty]=i;                 //加入队列 
				if(st<=ctx)                  //说明有可以与之换的，换 
				{
					x[nx[st]]--;
					y[i]--;
					cty--;
					if(x[nx[st]]<=0) st++;
					ans++;
				}
			}
			else
			{
				x[i]++;
				nx[++ctx]=i;
				if(st1<=cty)                //同上 
				{
					y[ny[st1]]--;
					x[i]--;
					ctx--;
					if(y[ny[st1]]<=0) st1++;
					ans++;
				}
			}
		}
		if(i-k>=1)
		{
			if(x[i-k]!=0)                  //有未处理完且下个点处理不了的 
			{
				ans+=x[i-k];
				x[i]+=x[i-k];
				if(nx[ctx]!=i) nx[++ctx]=i;
				x[i-k]=0;
			}
			if(y[i-k]!=0)                  //同上 
			{
				ans+=y[i-k];
				y[i]+=y[i-k];
				if(y[cty]!=i) ny[++cty]=i;
				y[i-k]=0;
			}
		}
	}
	printf("%lld\n",ans);
	return 0;
}
