~~说实话楼上楼下把我看急眼了，这么久没人写线性做法？？？~~

这里提供一种严格 $O(N)$ 的做法。

首先我们先可以保证 $n<m$，如果不那么显然可以转化。

接着显然黑白染色后两种颜色互不影响，这里只考虑一种颜色。

若我们所有边都选上，那么每个点会被涂两次，于是我们可以转化：最小覆盖=（所有边-最大独立集）。只需计算最大独立集即可。

考虑对于每一种放置方案，如果有一条这样的边。

![](https://cdn.luogu.com.cn/upload/image_hosting/yt5m891g.png)

那么必然会这样

![](https://cdn.luogu.com.cn/upload/image_hosting/iq1um2gw.png)

或者会这样

![](https://cdn.luogu.com.cn/upload/image_hosting/5f87zpcw.png)

于是我们感性理解，发现最终解肯定长得像这样

![](https://cdn.luogu.com.cn/upload/image_hosting/qpc1j5eo.png)

这个东西看起来堆得很紧密，似乎很好转移，于是我们可以考虑 dp,设 $dpa_i$ 表示选择 $a_i$ 且它上面的区域已决定的最大权值和，$dpb_i$ 类似。

转移只有以下几种情况（红色表示已决定区域，蓝色表示转移到的边，紫色表示转移时附加的贪心边）

![](https://cdn.luogu.com.cn/upload/image_hosting/t2dwbj9n.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/hwhib4cr.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/8ekkxwdc.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/311wxhcm.png)

虽然看起来很多，但其实就两种，变化一下转移函数就可以了。dp 状态是 $O(N)$ 的，转移数是 $O(1)$ 的，总共 $O(N)$。

~~然后我们通过了这题，然后打开了题解区，然后看到了特殊情况，然后寄了~~

对于这样一组样例，我们的程序寄了，~~怎么会是呢？~~

```
5 3
100 1 1 1 1 1 100
100 1 1 1 1 1 100
```

注意到前面我们说

>……如果有一条这样的边……

但事实上有的时候没有，所以我们需要特判一下这种情况。

![](https://cdn.luogu.com.cn/upload/image_hosting/qpzo8iqh.png)

这种情况可以枚举上方的分界点，然后发现下方的分界点必须在一个区间里，然后就可以用单调队列做到 $O(N)$ 啦！

附：代码（因为没有卡特判，所以我的特判可能是写挂的，如果发现特判挂了可以指出）

```cpp
#include<set>
#include<map>
#include<queue>
#include<vector>
#include<algorithm>
#include<bits/stdc++.h>
#define pr pair
#define f first
#define s second
#define ll long long
#define mp make_pair
#define pll pr<ll,ll>
#define pii pr<int,int>
#define piii pr<int,pii>
using namespace std;
ll a[400005],b[400005];
ll af[400005],bf[400005];
ll da[400005],db[400005];
ll spa[400005],spb[400005];
int dq[400005],l,r;
void add(int i)
{
	if(i<0) return;
	while(l<r)
	{
		int x=dq[r-1];
		if(spb[x]>spb[i]) break;
		r--;
	}
	dq[r++]=i;
}
void del(int i){
if(dq[l]==i) l++;}
int main()
{
	ios_base::sync_with_stdio(0);
	int n,m;
	cin>>n>>m;
	ll tot=0;
    for(int i=0;i<n+m-1;i++) cin>>a[i],tot+=a[i];
    for(int i=0;i<n+m-1;i++) cin>>b[i],tot+=b[i];
    if(n==1&&m==1)
    {
        cout<<min(a[0],b[0])<<endl;
        return 0;
    }
    int k=n+m-1;
    if(n<m)
    {
        swap(n,m);
        for(int i=0;i<k;i++) swap(a[i],b[i]);
        reverse(a,a+k);
    }
    for(int i=0;i<=k;i++) af[i+2]=af[i]+a[i];
    for(int i=0;i<=k;i++) bf[i+2]=bf[i]+b[i];
	//下面是特判
	ll ansa=0,ansb=0;//a[k-1] a[k-2]
	if(m>2)
	{
		for(int i=1;i<m-1;i++)
		{
			spa[i]=af[i+1]+bf[m-i];
			spb[i]=bf[k+i%2]-bf[k-i]+af[k+(k-n-i)%2]-af[n+i];
		}
		int st=m-(n-m+1)%2-1;
		for(int i=st;i>=n-(n-m)*2-2;i-=2) add(i);
		for(int i=1;i<m-1;i+=2)
		{
			ansa=max(ansa,spb[dq[l]]+spa[i]);
			add(n-(n-m)*2-i-3);
			del(n-i-1);
		}
		l=0;
		r=0;
		st=min(m-(n-m)%2-1,n-3);
		for(int i=st;i>=n-(n-m)*2-3;i-=2) add(i);
		for(int i=2;i<m-1;i+=2)
		{
			ansb=max(ansb,spb[dq[l]]+spa[i]);
			add(n-(n-m)*2-i-3);
			del(n-i-1);
		}
		if(k%2==0) swap(ansa,ansb);
	}
	//上面是特判
    da[0]=a[0];
    db[0]=b[0];
    da[1]=a[1];
    db[1]=b[1];
    for(int i=2;i<k;i++)
    {
        da[i]=da[i-2]+a[i];
        db[i]=db[i-2]+b[i];
        if(i>=m+1)
        {
            ll zy=db[i-m-1];
            if(i-m-1<m) zy+=af[m-(i-m-1)-1];
            if(i>=n) zy+=bf[k+n-i+(i-n+1)/2*2]-bf[k+n-i];
            da[i]=max(da[i],zy+a[i]);
            zy=da[i-m-1];
            if(i-m-1<m) zy+=bf[m-(i-m-1)-1];
            if(i>=n) zy+=af[k+n-i+(i-n+1)/2*2]-af[k+n-i];
            db[i]=max(db[i],zy+b[i]);
        }
    }
    if(m%2==0) cout<<tot-max(ansa,max(da[k-1],db[k-2]))-max(ansb,max(da[k-2],db[k-1]))<<endl;
    else cout<<tot-max(ansa,max(da[k-1],db[k-1]))-max(ansb,max(da[k-2],db[k-2]))<<endl;
	return 0;
}
```

~~怎么一半都是特判/oh~~
