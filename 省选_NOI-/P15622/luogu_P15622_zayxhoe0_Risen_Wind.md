我说这道题纯水题好吧。

模拟赛 T2，T1 挂飞了 T2 切了。

说回正题：这道题要求强制钦定每个数是唯一众数来计算区间最大长度。假设当前钦定的数为 $0$，区间为 $[l,r]$，那么我们可以得到要求就是：

$$\begin{cases}\sum_{i=l}^r[a_i=0]\gt\sum_{i=l}^r[a_i=1]\\\sum_{i=l}^r[a_i=0]\gt\sum_{i=l}^r[a_i=2]\\\sum_{i=l}^r[a_i=0]\gt\sum_{i=l}^r[a_i=3]\end{cases}$$

其中 $[a_i=x]$ 表示判断 $a_i$ 是否等于 $x$，如果等于结果为 $1$，否则为 $0$。

显然这个我们可以用前缀和优化一下：记 $s_{i,x}$ 表示前 $i$ 个数中等于 $x$ 的数的个数，那么我们就将条件转化为：

$$\begin{cases}s_{r,0}-s_{l-1,0}\gt s_{r,1}-s_{l-1,1}\\s_{r,0}-s_{l-1,0}\gt s_{r,2}-s_{l-1,2}\\s_{r,0}-s_{l-1,0}\gt s_{r,3}-s_{l-1,3}\end{cases}$$

移项一下就变成了：

$$\begin{cases}s_{r,0}-s_{r,1}\gt s_{l-1,0}-s_{l-1,1}\\s_{r,0}-s_{r,2}\gt s_{l-1,0}-s_{l-1,2}\\s_{r,0}-s_{r,3}\gt s_{l-1,0}-s_{l-1,3}\end{cases}$$

然后你会发现这是一个……四维偏序？因为还有一个隐含信息是 $l\le r$（可惜我不会）。

但实际上我们会发现答案是 $\max\{r-l+1\}$，那么如果 $l\gt r$，显然这个值为非正值，而我们知道答案是大于等于 $0$ 的，所以当出现 $l\gt r$ 时实际上对答案并没有任何影响，所以我们完全可以忽略掉 $l\le r$ 这一条限制！

现在我们考虑对答案做贡献，假设我们现在固定了 $r$，那么只要在范围内找到最小的 $l$ 就可以使贡献最大，这是显然的。

现在我们就将其转化为了一个三维偏序问题，随便用 CDQ 分治加树状数组维护一下就行了。

当然这个问题跟三维偏序的唯一区别在于三维偏序是大于等于，而这里是大于，解决方法很简单：根据 CDQ 分治的性质，当左边的最大值和右边最小值相等的时候就会出现大于等于做贡献的情况，那么我们用两棵不同的树状数组维护一下就完了。

时间复杂度：$O(n\log^2n)$。其他数字的做法是一样的。

代码：

```cpp
const int N=1e5+6;
struct info{
	int x,y,z,id;
}b[N],c[N];
struct seg_tree{
	int len,tr[N<<1];
	#define lowbit(x) (x&-x)
	void init(int x)
	{
		len=x;
		for(int i=0;i<=x;i++)
		{
			tr[i]=1e18;
		}
	}
	void update(int x,int y)
	{
		for(int i=x;i<=len;i+=lowbit(i))
		{
			tr[i]=min(tr[i],y);
		}
	}
	int query(int x)
	{
		int ans=1e18;
		for(int i=x;i;i-=lowbit(i))
		{
			ans=min(ans,tr[i]);
		}
		return ans;
	}
	void clear(int x)
	{
		for(int i=x;i<=len;i+=lowbit(i))
		{
			tr[i]=1e18;
		}
	}
	#undef lowbit
}tr1,tr2;
int n,ans,a[N],s[N][4];
void cdq(int l,int r)
{
	if(l==r)
	{
		return;
	}
	int mid=l+r>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	int mx=-1e18,mn=1e18;
	for(int i=l;i<=mid;i++)
	{
		mx=max(mx,b[i].x);
	}
	for(int i=mid+1;i<=r;i++)
	{
		mn=min(mn,b[i].x);
	}
	mx=max(mx,mn);
	int i=l,j=mid+1,len=l;
	while(i<=mid&&j<=r)
	{
		if(b[i].y<b[j].y)
		{
			if(b[i].x==mx)
			{
				tr2.update(b[i].z+n+1,b[i].id);
			}
			else
			{
				tr1.update(b[i].z+n+1,b[i].id);
			}
			c[len++]=b[i];
			i++;
		}
		else
		{
			ans=max(ans,b[j].id-tr1.query(b[j].z+n));
			if(b[j].x>mn)
			{
				ans=max(ans,b[j].id-tr2.query(b[j].z+n));
			}
			c[len++]=b[j];
			j++;
		}
	}
	while(i<=mid)
	{
		if(b[i].x==mx)
		{
			tr2.update(b[i].z+n+1,b[i].id);
		}
		else
		{
			tr1.update(b[i].z+n+1,b[i].id);
		}
		c[len++]=b[i];
		i++;
	}
	while(j<=r)
	{
		ans=max(ans,b[j].id-tr1.query(b[j].z+n));
		if(b[j].x>mn)
		{
			ans=max(ans,b[j].id-tr2.query(b[j].z+n));
		}
		c[len++]=b[j];
		j++;
	}
	for(i=l;i<=mid;i++)
	{
		tr1.clear(b[i].z+n+1);
		tr2.clear(b[i].z+n+1);
	}
	for(i=l;i<=r;i++)
	{
		b[i]=c[i];
	}
}
void solve(int x)
{
	tr1.init(n<<1|1);
	tr2.init(n<<1|1);
	for(int i=1;i<=n;i++)
	{
		b[i].id=i;
		int *p=&b[i].x;
		for(int j=0;j<4;j++)
		{
			if(j==x)
			{
				continue;
			}
			*p=s[i][x]-s[i][j];
			if(p==&b[i].x)
			{
				p=&b[i].y;
			}
			else
			{
				p=&b[i].z;
			}
		}
	}
	b[n+1].x=b[n+1].y=b[n+1].z=b[n+1].id=0;
	sort(b+1,b+n+2,[&](info x,info y)
	{
		return x.x<y.x||x.x==y.x&&x.y<y.y||x.x==y.x&&x.y==y.y&&x.z<y.z||x.x==y.x&&x.y==y.y&&x.z==y.z&&x.id<y.id;
	});
	ans=0;
	for(int i=1;i<=n;i++)
	{
		if(a[i]==x)
		{
			ans=1;
		}
	}
	cdq(1,n+1);
	write(ans);
	putchar(' ');
}
signed main()
{
	n=read();
	read(a+1,a+n+1);
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<4;j++)
		{
			s[i][j]=s[i-1][j];
		}
		s[i][a[i]]++;
	}
	solve(0);
	solve(1);
	solve(2);
	solve(3);
	return 0;
}
```
