### 很好的线段树蓝题，升华相当多方面的线段树理解
（另外提示一下，题目中——包括简要题意中所说的封锁操作的“覆盖”有模糊的地方，实测应该是结束封锁时间在前的会被在后的覆盖而反之不会）

------------

## 痛苦的试错
乍一看 lazytag 板子题？仅仅加了一个封锁操作，我们岂不是只要类比 `lazy_add` , `lazy_mul` 加一个 `lazy_lock` 存一下每个目的封锁区间全包含节点的时间，如果 add 和 mul 操作时间小于该节点 `lock[nown]` 时间就返回，否则访问左右区间即可？

**然而会遇到第一个错误——这是由 lazytag 过程理解不深导致的：**

倘若 lock 区间为 `lazy_add/mul` 区间的子区间，打上 `lazy_add/mul` 标记时压根不会访问到 lock 区间，直接全 WA 。

于是解决也很简单，我在标 `lazy_lock` 的时候路径上所有节点都标上 `flag[nown]=1` 不就行了？如果打 `lazy_add/mul` 标记的节点有个 flag 标记，那就向下到`flag[nown]==0` 的节点再打 `lazy_add/mul` 标记。如此一来，复杂度也最多和上次 `lazy_lock` 一样，都是同阶 $Θ(\log n)$ 的不是吗？于是满满意意调出代码——

**然而会遇到第二个错误——这是由 lazytag 复杂度理解不深导致的：**

实际上真有大怨种不严格证正确性就去调一下的话（譬如我），就会感受到所花时间全然白费之绝望的美妙！![](https://cdn.luogu.com.cn/upload/image_hosting/skaohpx2.png)——为什么会 33pt tle 呢？

我们来思考这样一个答案往往容易被忽视的问题：为什么 "lazy tag" 会降低 **add 和 mul 操作**的复杂度？

因为一段区间被划分成的小块在访问最深层小块 ($\log n$) 的路上就已经顺便做上了 `lazy_add` 标记，因此复杂度只是改变了常数（ $×2$ ）而不是改变量级（变为 $n$ ）。**但如果区间不连续，那么这种方法就立刻失效**（实际上这所谓不连续的区间就等价于几段区间），**每次我们都要扫完每个小区间包含的深度最深的节点才能为所有小块加上标记**，复杂度最坏就变为 $Θ(t\log n)$ （其中 $t$ 为小区间数），由于 $t<l_i/2<n/2$ ，我们惊人惊到姥姥家地发现，单次修改区间退化成了 $l/2$ 次单点修改 ($Θ(n\log n)$) 。倘若前 $n/2$ 次操作封锁了偶数位的单个点至结束，余下每次 add/mul 操作整个序列 $1～n$ ，(假设这是个完全二叉树的话)总复杂度甚至会来到 $Θ(nm\log n)$ ！

于是我们会发现这条路基本不可能走通了，因为底层思想依旧是老老实实更新每个没锁的小区间，无论怎么样一次操作都会有 $≥Θ(t)$ 的复杂度。那么我们何不换一个思路：

## 正解的思路

既然无法具体下分到每个小区间进行操作，那么我们不妨直接类比 "lazy tag" 思想直接对大区间进行整体操作，**省去不必要的信息以降低复杂度**。

我们会发现，和原版 "lazy tag" 不关心区间具体包含各元素之值一样，**含有封锁小区间的区间依然不关心各个封锁小区间的值而只关心它们的总和和个数，知道区间总值和封锁总值即可使用 `lazy_mul` ，知道区间长度和封锁个数即可使用 `lazy_add` 。** 我们只需要加上 `lock_sum` 和 `lock_cnt` 两个数组，每次封锁操作将全包含的区间：

`lock_sum[nown]=val[nown],lock_cnt[nown]=r-l+1`

并且 `pushup` 时更新父节点信息即可。每次 `lazy_add/mul` （只要不是区间全封锁）依旧是正常打而不管是否含有封锁，只是计算区间值和下传 `lazy_add/mul` 时要计入两个 lock 数组的影响。

**终于来到了最后一个问题——如何“解封”？**

我们之前的思路都是存储每个封锁区间的时间，修改操作的时候直接拿出来比较，从而轻松排除时间的影响。而现在每个区间的两个 lock 数组不包含时间这一维度的任何考量，又由于（该死的）互相覆盖机制不好去存储每次 lock 区间的 $sum$ 和 $cnt$ （因为你还得维护重叠区间的时间信息，多重重叠又咋办？），所以换个思路，最简单直接的方法应该是把时间这一维从维护数据中剔除掉——那么直接在主函数对应时间里加一个解封操作不就好了吗？我们只需要严格消除封锁操作的影响，将全包含区间的两个 lock 数组置零并且上传即可。

但如何解决封锁区间重叠覆盖的问题？实际上我们可以直接计数，每次封锁全包含的区间时便加一 `lock_tag[nown]` 计数，解封时减一计数，仅计数为零时才置零即可。

（注意细节，不能也不需要将 lock 有关的任何数组下传：一方面，不需要是因为修改和查询都不需要全封锁区间的 lock 相关数据，未全封锁的区间的 lock 数据又都是由子节点上传得来的根本不需要下传；另一方面，不能是因为解封时如果子区间仍有封锁信息将不能消除干净影响后续操作，想消干净就得花复杂度）

附代码：（顺带一提这题非常卡常，难道是我的代码问题吗？这不能够啊这！わからない、わかんないよ∼......我已经竭尽所能优化了还是只能吸氧）
![](https://cdn.luogu.com.cn/upload/image_hosting/bp5axkzt.png)
```cpp
#include<bits/stdc++.h>
#define N 800005
using namespace std;

long long cnt,n,m,tree[N],val[N],a[N],lazy_mul[N],lock_tag[N],lazy_add[N],mod=1000000007,lazy_lock[N],lock_sum[N],lock_cnt[N],lazy_unlock[N];//先乘后加
struct store{long long l,r;};
vector<store>unl[N];

inline long long rd()
{
	long long ans=0/*,ops=1*/;
	char ch=getchar();
	while(ch<'0'||ch>'9'){/*if(ch=='-')ops=-1;*/ch=getchar();}
	while(ch<='9'&&ch>='0')ans=(ans<<1)+(ans<<3)+(ch^48),ch=getchar();
	return ans/*ops*/;
}

inline void pushdown(long long nown,long long l,long long r)
{
	long long mid=l+r>>1;
	if(lock_tag[nown<<1]==0)
	{
		lazy_mul[nown<<1]=(lazy_mul[nown<<1]*lazy_mul[nown])%mod;
		lazy_add[nown<<1]=(lazy_add[nown<<1]*lazy_mul[nown])%mod;
		lazy_add[nown<<1]=(lazy_add[nown<<1]+lazy_add[nown])%mod;
		val[nown<<1]=((val[nown<<1]*lazy_mul[nown]-lock_sum[nown<<1]*(lazy_mul[nown]-1)+(mid-l+1-lock_cnt[nown<<1])*lazy_add[nown])%mod+mod)%mod;	
	}
	if(lock_tag[nown<<1|1]==0)
	{
		lazy_mul[nown<<1|1]=(lazy_mul[nown<<1|1]*lazy_mul[nown])%mod;
		lazy_add[nown<<1|1]=(lazy_add[nown<<1|1]*lazy_mul[nown])%mod;
		lazy_add[nown<<1|1]=(lazy_add[nown<<1|1]+lazy_add[nown])%mod;
		val[nown<<1|1]=((val[nown<<1|1]*lazy_mul[nown]-lock_sum[nown<<1|1]*(lazy_mul[nown]-1)+(r-mid-lock_cnt[nown<<1|1])*lazy_add[nown])%mod+mod)%mod;
	}
	lazy_add[nown]=0,lazy_mul[nown]=1;
}

void build_tree(long long l,long long r,long long nown)
{
	lazy_mul[nown]=1;
	if(l==r){val[nown]=a[l];return;}
	long long mid=l+r>>1;
	build_tree(l,mid,nown<<1);
	build_tree(mid+1,r,nown<<1|1);
	val[nown]=(val[nown<<1]+val[nown<<1|1])%mod;
}

void add(long long stdl,long long stdr,long long l,long long r,long long nown,long long k)
{
	if(lock_tag[nown])return;
	if(l>=stdl&&r<=stdr)
	{
		lazy_add[nown]=(lazy_add[nown]+k)%mod;val[nown]=(val[nown]+(r-l+1-lock_cnt[nown])*k)%mod;
		return;
	}
	pushdown(nown,l,r);
	long long mid=l+r>>1;
	if(mid>=stdl)add(stdl,stdr,l,mid,nown<<1,k);
	if(mid+1<=stdr)add(stdl,stdr,mid+1,r,nown<<1|1,k);
	if(lock_tag[nown]==0)
	{
		val[nown]=(val[nown<<1]+val[nown<<1|1])%mod;
		lock_sum[nown]=(lock_sum[nown<<1]+lock_sum[nown<<1|1])%mod;
		lock_cnt[nown]=lock_cnt[nown<<1]+lock_cnt[nown<<1|1];		
	}
}
void mul(long long stdl,long long stdr,long long l,long long r,long long nown,long long k)
{
	if(lock_tag[nown])return;
	if(l>=stdl&&r<=stdr)
	{
		lazy_mul[nown]=(lazy_mul[nown]*k)%mod,lazy_add[nown]=(lazy_add[nown]*k)%mod,val[nown]=(val[nown]*k-lock_sum[nown]*(k-1))%mod;
		return;
	}
	pushdown(nown,l,r);
	long long mid=l+r>>1;
	if(mid>=stdl)mul(stdl,stdr,l,mid,nown<<1,k);
	if(mid+1<=stdr)mul(stdl,stdr,mid+1,r,nown<<1|1,k);
	if(lock_tag[nown]==0)
	{
		val[nown]=(val[nown<<1]+val[nown<<1|1])%mod;
		lock_sum[nown]=(lock_sum[nown<<1]+lock_sum[nown<<1|1])%mod;
		lock_cnt[nown]=lock_cnt[nown<<1]+lock_cnt[nown<<1|1];		
	}
}
void loc(long long stdl,long long stdr,long long l,long long r,long long nown)
{
	if(l!=r)pushdown(nown,l,r);
	if(l>=stdl&&r<=stdr)
	{
		lock_cnt[nown]=r-l+1;lock_sum[nown]=val[nown];lock_tag[nown]++;
		return;
	}
	long long mid=l+r>>1;
	if(mid>=stdl)loc(stdl,stdr,l,mid,nown<<1);
	if(mid+1<=stdr)loc(stdl,stdr,mid+1,r,nown<<1|1);
	if(lock_tag[nown]==0)
	{
		val[nown]=(val[nown<<1]+val[nown<<1|1])%mod;
		lock_sum[nown]=(lock_sum[nown<<1]+lock_sum[nown<<1|1])%mod;
		lock_cnt[nown]=lock_cnt[nown<<1]+lock_cnt[nown<<1|1];		
	}
}
void unloc(int stdl,int stdr,int l,int r,int nown)
{
	if(l>=stdl&&r<=stdr)
	{
		if(--lock_tag[nown]==0)
		{
			if(l!=r)
			{
				lock_sum[nown]=(lock_sum[nown<<1]+lock_sum[nown<<1|1])%mod;
				lock_cnt[nown]=lock_cnt[nown<<1]+lock_cnt[nown<<1|1];
				val[nown]=(val[nown<<1]+val[nown<<1|1])%mod;
			}
			else lock_sum[nown]=lock_cnt[nown]=0;		
		}
		return;
	}
	pushdown(nown,l,r);
	long long mid=l+r>>1;
	if(mid>=stdl)unloc(stdl,stdr,l,mid,nown<<1);
	if(mid+1<=stdr)unloc(stdl,stdr,mid+1,r,nown<<1|1);
	if(lock_tag[nown]==0)
	{
		val[nown]=(val[nown<<1]+val[nown<<1|1])%mod;
		lock_sum[nown]=(lock_sum[nown<<1]+lock_sum[nown<<1|1])%mod;
		lock_cnt[nown]=lock_cnt[nown<<1]+lock_cnt[nown<<1|1];
	}
}
long long qry(long long stdl,long long stdr,long long l,long long r,long long nown)
{
	if(l>=stdl&&r<=stdr)return val[nown];
	long long mid=l+r>>1,ans=0;
	pushdown(nown,l,r);
	if(mid>=stdl)ans=(ans+qry(stdl,stdr,l,mid,nown<<1))%mod;
	if(mid+1<=stdr)ans=(ans+qry(stdl,stdr,mid+1,r,nown<<1|1))%mod;
	return ans;
}
int main()
{
	cin>>n>>m;
	for(register int i=1;i<=n;i++)
	{
		a[i]=rd()%mod;
	}
	build_tree(1,n,1);
	for(register int i=1;i<=m;i++)
	{
		long long op=rd(),b,c,d;
		if(op==1)b=rd(),c=rd(),d=rd()%mod,add(b,c,1,n,1,d);
		if(op==2)b=rd(),c=rd(),d=rd()%mod,mul(b,c,1,n,1,d);
		if(op==3)b=rd(),c=rd(),d=rd(),loc(b,c,1,n,1),unl[i+d].push_back({b,c});
		if(op==4)b=rd(),c=rd(),cout<<qry(b,c,1,n,1)<<endl;
		while(!unl[i].empty()){unloc(unl[i].back().l,unl[i].back().r,1,n,1),unl[i].pop_back();}
	}
}
```
