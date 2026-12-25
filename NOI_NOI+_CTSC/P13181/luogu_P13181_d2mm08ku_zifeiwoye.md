矩阵树定理。

考虑到 $K$ 并不是很大，所以我们可以采用随机化的算法，每次随出来一张图，跑一遍矩阵树定理就过了。

注意生成树的个数可能很多，有两种做法：一个是啥时候高消行列式的值大于 $10^4$ 了就返回，或者开 `double` 存一下。

不要 RE 多了数组开可大，要不然 `memset` 跑可慢。

简单调参，卡卡常，最后还有在 $K\le 22$ 时输出一个环就能轻松最优解。

---

看官解还有启发式做法，但我不会。

:::success[code]
代码只放关键的。

```cpp
memset(a,0,sizeof(a));
memset(tmp,0,sizeof(tmp));
int n=rng()%3+10;
for(int i=1;i<=n;i++)
{
	for(int j=i+1;j<=n;j++)
	{
		if(rng()%4==0)
		{
			tmp[i][j]=tmp[j][i]=1;
			a[i][j]=a[j][i]=-1;
			a[i][i]++;
			a[j][j]++;
		}
	}
}
int res=gauss(n-1);
if(res!=-1&&to[res]!=0&&ans[res].size()==0)
{
	cnt++;
	for(int i=1;i<=n;i++)
	{
		string s;
		for(int j=1;j<=n;j++)
		{
			if(i==j)
			{
				s+="0";
				continue;
			}
			s+=tmp[i][j]?"1":"0";
		}
		ans[res].emplace_back(s);
	}
}
```
:::
