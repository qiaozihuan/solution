> 哥哥的身体浮在空中…
>
> 我无言地跳了出去。
>
> 啊啊…是这样啊…
>
> 由岐姐也是这种心情啊…
>
> 并没有什么道理可言…
>
> 只是因为喜欢的人向着天空跳下去了…
>
> 我想要抓住那个身体…
>
> 我——

第 $\color{red}26$ 道 Ynoi。

首先可以把每种颜色的贡献分开考虑，那么就是对于每一种颜色问有多少种子区间选法使得其在拼起来后的序列中存在。

考虑到存在是极为难算的，直接转成不存在，那么不存在的总方案数就是在每一个序列中选一个不存在的子序列中的方案数的乘积。

那么这样我们可以单独考虑每个序列。

不存在的方案数就是 $\sum\binom{p_{i+1}-p_i}{2}$，其中 $p_i$ 表示目前在考虑的这个元素的在目前在考虑的这个序列中的出现次数。

这样不带修就做完了。

带修的话，考虑每一次更改相当于删一个元素加一个元素，显然就是把一段区间分割成了两段，或者是把两段区间合并了，那么我们需要找到前驱后继，然后维护每一个序列的情况就是 trival 的。可以考虑用 set 维护，需要离散化一下。

有一个细节是即使是离散化之后，你也有可能要开 $10^5\times 10^5$ 个 set（第 $i$ 个序列只有一个元素且是 $i$，就会有这种情况），所以处理方案就是对于每个元素开一个 `set<pair<int,int> >`，把每个元素出现的序列和位置一起记下来，也就是不要对于每个序列都开一个。两边放上哨兵节点，如果前驱后继出来的元素不在这个序列里，那么就视作该序列的第一个或最后一个即可。

非常好的一点是模数为素数，所以我们可以快速在一个元素增加的时候求出整个数组乘积的变化。

这里有两个细节。

第一个细节是元素可能是 $0$，不要紧，我们只需要维护所有不等于 $0$ 的值的乘积即可，由于最后还要知道在求值的时候序列里有没有 $0$，所以需要维护 $0$ 的个数。

第二个细节和上面 set 的问题一样，你要存  $10^5\times 10^5$ 个元素，不过里面有很多是 $\frac{len_i(len_i+1)}{2}$。解决方案是对于每一种颜色开个 `map`。

哦，输入的时候还有一个细节，就是你并不知道数组要开多大，如果开 $10^5$ 的话又是 $10^5\times 10^5$，然后如果你不想用指针的话就开个 `vector` 吧，总之差不多就做完了。

最后一点，不要线性预处理逆元，空间不够。

时间复杂度 $O(n\log n)$，常数非常大，幸好这道题是 Ynoi 中罕见的不卡常题。

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=19260817;
int n,m,c,su,ans,tot=1,cnt,len[200005],b[200005],mul[200005],zec[200005],tmp[200005],vis[200005],x[200005],y[200005],z[200005];
vector<int>a[200005];set<pair<int,int> >s[200005];map<int,int>w[200005];
int read()
{
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
int qpow(int a,int x)
{
	if(x==0)return 1;
	if(x==1)return a;
	int c=qpow(a,x/2),y=qpow(a,x%2);
	return c*y%mod*c%mod;
}
void add(int x,int y,int v)
{
	int fl=0;
	(ans-=mul[v]*(!zec[v]))%=mod;
	auto p=s[v].upper_bound(make_pair(x,y));
	int r=(p->first==x?p->second:len[x]+1);
	auto q=prev(s[v].lower_bound(make_pair(x,y)));
	int l=(q->first==x?q->second:0);
	if(w[v].find(x)==w[v].end())w[v][x]=len[x]*(len[x]+1)/2%mod;
	if(!w[v][x]){zec[v]--;fl=1;}
	int ml=mul[v]*qpow(w[v][x],mod-2)%mod;
	(w[v][x]-=(y-l)*(r-y)%mod)%=mod;
	if(fl)
	{
		if(w[v][x])(mul[v]*=w[v][x])%=mod;
		else zec[v]++;
	}
	else if(w[v][x])mul[v]=ml*w[v][x]%mod;
	else{mul[v]=ml;zec[v]++;}
	s[v].insert(make_pair(x,y));
	(ans+=mul[v]*(!zec[v]))%=mod;
}
void del(int x,int y,int v)
{
	int fl=0;
	(ans-=mul[v]*(!zec[v]))%=mod;
	auto p=s[v].upper_bound(make_pair(x,y));
	int r=(p->first==x?p->second:len[x]+1);
	auto q=prev(s[v].lower_bound(make_pair(x,y)));
	int l=(q->first==x?q->second:0);
	if(w[v].find(x)==w[v].end())w[v][x]=len[x]*(len[x]+1)/2%mod;
	if(!w[v][x]){zec[v]--;fl=1;}
	int ml=mul[v]*qpow(w[v][x],mod-2)%mod;
	(w[v][x]+=(y-l)*(r-y)%mod)%=mod;
	if(fl)
	{
		if(w[v][x])(mul[v]*=w[v][x])%=mod;
		else zec[v]++;
	}
	else if(w[v][x])mul[v]=ml*w[v][x]%mod;
	else{mul[v]=ml;zec[v]++;}
	s[v].erase(make_pair(x,y));
	(ans+=mul[v]*(!zec[v]))%=mod;
}
signed main()
{
	n=read();m=read();
	for(int i=1;i<=n;i++)
	{
		a[i].push_back(0);len[i]=read();
		(tot*=len[i]*(len[i]+1)/2%mod)%=mod;
	}
	for(int i=1;i<=n;i++)for(int j=1;j<=len[i];j++)
	{
		a[i].push_back(read());
		b[++su]=a[i][j];
	}
	for(int i=1;i<=m;i++)
	{
		x[i]=read();y[i]=read();z[i]=read();
		b[++su]=z[i];
	}
	sort(b+1,b+su+1);
	c=unique(b+1,b+su+1)-b-1;
	for(int i=1;i<=c;i++)
	{
		mul[i]=tot;
		s[i].insert(make_pair(0,0));
	}
	for(int i=1;i<=n;i++)for(int j=1;j<=len[i];j++)a[i][j]=lower_bound(b+1,b+c+1,a[i][j])-b;
	for(int i=1;i<=m;i++)z[i]=lower_bound(b+1,b+c+1,z[i])-b;
	for(int i=1;i<=n;i++)
	{
		cnt=0;
		for(int j=1;j<=len[i];j++)
		{
			if(!vis[a[i][j]]){vis[a[i][j]]=1;tmp[++cnt]=a[i][j];}
			s[a[i][j]].insert(make_pair(i,j));
		}
		for(int j=1,sum,lt,cl;j<=cnt;j++)
		{
			sum=vis[cl=tmp[j]]=0;
			auto st=s[cl].lower_bound(make_pair(i,0));
			for(auto it=st;it!=s[cl].end();it++)
			{
				lt=it->second-(it==st?0:prev(it)->second);
				(sum+=lt*(lt-1)/2%mod)%=mod;
			}
			lt=len[i]+1-s[cl].rbegin()->second;
			(sum+=lt*(lt-1)/2%mod)%=mod;
			w[cl][i]=sum;
			(mul[cl]*=qpow(len[i]*(len[i]+1)/2%mod,mod-2))%=mod;
			if(sum)(mul[cl]*=sum)%=mod;else zec[cl]++;
		}
	}
	for(int i=1;i<=c;i++)(ans+=mul[i]*(!zec[i]))%=mod;
	printf("%lld\n",((tot*c-ans)%mod+mod)%mod);
	for(int i=1;i<=c;i++)s[i].insert(make_pair(n+1,0));
	for(int i=1;i<=m;i++)
	{
		del(x[i],y[i],a[x[i]][y[i]]);
		add(x[i],y[i],a[x[i]][y[i]]=z[i]);
		printf("%lld\n",((tot*c-ans)%mod+mod)%mod);
	}
}
```
