神秘构造题，考试 T1，花了两个小时才构造出来。

对于复杂的构造题，我们可以从最简单的情况出发。

假设 $k=1$，那么显然你直接把整个完全图取出来就行了。

假设 $k=2$，考虑先把整个图分成 $p$ 份，每份有 $p$ 个点，那么对于每一份之内的图显然跟上面是同样的做法。

考虑怎么把这 $p$ 份合成一份。我们将每一份横向排列开，然后单独形成一层，于是就变成了我们如何通过层与层之间的连边让它成为一个完全图。

我们考虑连第一层的第一个点要连哪些点，显然下一层的每个点都要和它连成一条边，那么我们可以考虑能不能在保持上下层差值的情况下将它扩展。答案显然是可以的，也就是说我们的构造会是这样的：

![](https://cdn.luogu.com.cn/upload/image_hosting/ckijdkbg.png)

如果超出去了就循环回开头就行。

然后对于第一层的每个点都干一遍这个操作就行了。

显然每次连边都有唯一的起点和终点，所以不可能再连一次相同的起点和终点。

代码：

```cpp
int p,k;
void solve(int l,int r)
{
	int len=(r-l+1)/p;
	if(len==1)
	{
		for(int i=l;i<=r;i++)
		{
			write(i);
			putchar(' ');
		}
		putchar('\n');
		return;
	}
	for(int i=l;i<=r;i+=len)
	{
		solve(i,i+len-1);
	}
	for(int c=0;c<len;c++)
	{
		for(int i=l;i<=l+len-1;i++)
		{
			int now=i;
			for(int j=0;j<p;j++)
			{
				write(now+j*len);
				putchar(' ');
				now+=c;
				if(now>l+len-1)
				{
					now-=len;
				}
			}
			putchar('\n');
		}
	}
}
signed main()
{
	p=read(),k=read();
	int n=1;
	for(int i=1;i<=k;i++)
	{
		n*=p;
	}
	int ans=(n*(n-1)/2)/(p*(p-1)/2);
	puts("YES");
	if(p==2)
	{
		for(int i=0;i<n;i++)
		{
			for(int j=i+1;j<n;j++)
			{
				write(i);
				putchar(' ');
				write(j);
				putchar('\n');
			}
		}
		return 0;
	}
	solve(0,n-1);
	return 0;
}
```
