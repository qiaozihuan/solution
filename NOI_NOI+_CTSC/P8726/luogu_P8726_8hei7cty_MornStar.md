# [蓝桥杯 2020 省 AB3] 旅行家

## 题目描述

从前，在海上有 $n$ 个岛屿，编号 $1$ 至 $n$。居民们深受洋流困扰，无法到达比自己当前所在岛屿编号更小的岛屿。经过数年以后，岛屿上的人数随着岛屿的编号递增（可能相等）。作为一名出色的旅行家（$\mathrm{RP}$ 学家），你想从 $1$ 号岛屿出发开启一次旅程，以获得更多的 $\mathrm{RP}$，因为受到海洋的洋流影响，你只能去到比当前岛屿编号更大的岛屿。因为你比较善良，你会在离开一个岛屿的时候将你的 $\mathrm{RP}$ 分散给岛民，具体地：你的 $\mathrm{RP}$ 会除以 $2$（用去尾法取整，或者说向零取整）（当你的 $\mathrm{RP}$ 小于零时，岛民也依旧要帮你分担，毕竟你们已经建立起了深厚的友谊)。

第 $i$ 号岛屿有 $T_{i}$ 人，但是你很挑剔，每次你从 $j$ 号岛屿到达 $i$ 号岛屿时，你只会在到达的岛屿上做 $T_{i} \times T_{j}$ 件好事（一件好事可以获得 $1$ 点 $\mathrm{RP}$ )。

唯一不足的是，由于你在岛上住宿，劳民伤财，你会扣除巨量 RP，第 $i$ 号岛屿的住宿扣除 $F_{i}$ 点 $\mathrm{RP}$。

注意: 将离开一个岛屿时，先将 $\mathrm{RP}$ 扣除一半，再扣除住宿的 $\mathrm{RP}$，最后在 新到达的岛屿上做好事，增加 $\mathrm{RP}$。离开 $1$ 号岛屿时需要扣除在 $1$ 号岛屿住宿的 $\mathrm{RP}$，当到达这段旅程的最后一个岛屿上时，要做完好事，行程才能结束，也就是说不用扣除在最后到达的岛屿上住宿的 $\mathrm{RP}$ 。

你因为热爱旅行（RP），所以从 $1$ 号岛屿开始旅行，初始时你有 $0$ 点 $\mathrm{RP}$。你希望选择一些岛屿经过，最终选择一个岛屿停下来，求最大的 $\mathrm{RP}$ 值是多少?

$1 \leq n \leq 5\times10^5,1 \leq T_{i} \leq 20000,1 \leq F_{i} \leq 2\times 10^8$。

## 思路

首先我们设 $dp_i$ 为到达第 $i$ 座岛屿时的最大 $\mathrm{RP}$ 值。

则马上可以看出一个明显的递推式：
$$
dp_i=\max_{j=1}^{i-1}(T_i \times T_j+\lfloor \frac{dp_j}{2} \rfloor-F_j)
$$

可以得到一个 $n^2$ 的做法。~~再通过一些乱搞可以得到 $90pts$。~~

由于 $T_i$ 和 $\lfloor \frac{dp_j}{2} \rfloor-F_j$ 确定，我们可以把 $T_j$ 看成 $k$，$\lfloor \frac{dp_j}{2} \rfloor-F_j$ 看成 $b$。

则原式变成了:
$$
dp_i=\max_{j=1}^{i-1}(k\times T_i+b)
$$
是几个一次函数求最大值的形式，可以转换成维护下凸包，可怎么去维护是一个问题，于是，李超线段树应运而生。

# 李超线段树

一句话概括：**李超线段树是一种用于维护平面直角坐标系内线段关系的数据结构。**

其通常可以用于 DP 的斜率优化。

李超线段树主要支持两个操作：
-  在平面直角坐标系中加入一条直线（线段）。
-  查询与直线 $x=k$ 相交的直线交点纵坐标最大（最小）值。

与普通线段树不同的是，李超线段树的懒标记是一条线段（真·线段树）。

## 插入操作
若该区间无标记，直接打上用该线段更新的标记。

如果该区间已经有标记了，由于标记难以合并，只能把标记下传。但是子节点也有自己的标记，也可能产生冲突，所以我们要递归下传标记。

假设现在只有一条线段与其相交，如图：
![](https://cdn.luogu.com.cn/upload/image_hosting/jv9x4p4i.png)

在中点处，绿线的值大于蓝线，所以 $[l,r]$ 区间的懒标记则是绿线，然后递归更新 $[l,mid]$ 的懒标记。

借用 OI wiki 的话：

如果新线段 $f$ 更优，则将 $f$ 和 $g$ 交换。那么现在考虑在中点处 $f$ 不如 $g$ 优的情况：

1. 若在左端点处 $f$ 更优，那么 $f$ 和 $g$ 必然在左半区间中产生了交点，f 只有在左区间才可能优于 $g$，递归到左儿子中进行下传；
2. 若在右端点处 $f$ 更优，那么 $f$ 和 $g$ 必然在右半区间中产生了交点，f 只有在右区间才可能优于 $g$，递归到右儿子中进行下传；
3. 若在左右端点处 $g$ 都更优，那么 $f$ 不可能成为答案，不需要继续下传。
4. 除了这两种情况之外，还有一种情况是 $f$ 和 $g$ 刚好交于中点，在程序实现时可以归入中点处 $f$ 不如 $g$ 优的情况，结果会往 $f$ 更优的一个端点进行递归下传。

最后将 $g$ 作为当前区间的懒标记。

线段树 $\log{n}$ 的树高和递归下传的决策是李超线段树时间复杂度的保证。

在实际插入时我们还要先找到加入线段所处的区间，在原线段树上分成 $\log{n}$ 块分别递归下传（直线则可以不用）。

```cpp
int cmp(line a,line b,long long x){
	double vala=a.calc(x),valb=b.calc(x);
	if(vala-valb>eps)	return 1;
	else if(vala-valb<-eps)	return -1;
	return 0;
}
void change(int p,int l,int r,int num){
	int mid=(l+r)>>1;
	int ansmid=cmp(li[num],li[lazy[p]],mid);
	if(ansmid>0)	swap(num,lazy[p]);
	int ansl=cmp(li[num],li[lazy[p]],l),ansr=cmp(li[num],li[lazy[p]],r);
	if(ansl>0||(!ansl&&num<lazy[p]))	change(ls(p),l,mid,num);
	if(ansr>0||(!ansr&&num<lazy[p]))	change(rs(p),mid+1,r,num);
}//递归下传
void update(int p,int l,int r,int re_l,int re_r,int num){
	if(l>=re_l&&r<=re_r)    change(p,l,r,num);
	else if(!(r<re_l||l>re_r)){
		int mid=(l+r)>>1;
		update(ls(p),l,mid,re_l,re_r,num);
		update(rs(p),mid+1,r,re_l,re_r,num);
	}    
}// 直线可以省略的部分

```
以下是加入一条线段所用的代码
```cpp
void add(int xa,int ya,int xb,int yb){
	if(xa==xb)	li[++cnt]={0,max(ya,yb)};//特判斜率不存在情况
	else	li[++cnt].k=(yb-ya)*1.0/(xb-xa),li[cnt].b=ya-li[cnt].k*xa;
	update(1,1,mod1,min(xa,xb),max(xa,xb),cnt);
}
```
## 查询操作

李超线段树的查询操作跟普通的线段树差不多，但是李超线段树使用的**标记永久化**的技巧，为了保证时间复杂度而不会下传懒标记，所以最大值应由查询路径上所有懒标记线段的最大取值决定。
```cpp
struct answer{double x;int num;};
answer cmp(answer a,answer b){
	if(a.x-b.x>eps) return a;
	else if(a.x-b.x<-eps)   return b;
	return (a.num<b.num?a:b);
}
answer query(int p,int l,int r,int x){
	int mid=(l+r)>>1;
	answer ret={li[lazy[p]].calc(x),lazy[p]};
	if(l==r)	return ret;
	if(x<=mid)	return cmp(ret,query(ls(p),l,mid,x));
	else	return cmp(ret,query(rs(p),mid+1,r,x));
}
```

再次看向引入的题，我们发现维护直线下凸包就是维护最大值，用李超线段树解决即可。

tips：对于加入直线的题，可以省略 update 直接从左右边界递归下传即可

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,dp1[500005],dp2[500005],a[500005],f[500005],ans;
struct line{
	long long k,b;
	long long calc(long long x){return k*x+b;}
}li[500005];
int cmp(line a,line b,long long x){
	long long vala=a.calc(x),valb=b.calc(x);
	if(vala>valb)	return 1;
//	else if(vala<valb)	return -1;
	return 0;
}
int lazy[80005];
int ls(int x){return x<<1;}
int rs(int x){return x<<1|1;}
void change(int p,int l,int r,int num){
	int mid=(l+r)>>1;
	if(cmp(li[num],li[lazy[p]],mid))	swap(num,lazy[p]);
	bool ansl=cmp(li[num],li[lazy[p]],l),ansr=cmp(li[num],li[lazy[p]],r);
	if(ansl)	change(ls(p),l,mid,num);
	if(ansr)	change(rs(p),mid+1,r,num);
}
long long query(int p,int l,int r,int x){
	int mid=(l+r)>>1;
	long long ret=li[lazy[p]].calc(x);
	if(l==r)	return ret;
	if(x<=mid)	return max(ret,query(ls(p),l,mid,x));
	else	return max(ret,query(rs(p),mid+1,r,x));
}
int main(){
//    freopen("traveller.in","r",stdin);
//    freopen("traveller.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    // double st=clock();
    memset(dp1,-0x3f,sizeof(dp1));
    memset(dp2,-0x3f,sizeof(dp2));
    cin>>n;
    for(int i=1;i<=n;i++)   cin>>a[i];
    for(int i=1;i<=n;i++)   cin>>f[i];
    li[0].b=LLONG_MIN,dp1[1]=0,dp2[1]=-f[1],li[1]={a[1],dp2[1]};
	change(1,1,20000,1);
	for(int i=2;i<=n;i++){
		dp1[i]=query(1,1,20000,a[i]);
		dp2[i]=dp1[i]/2-f[i];
		li[i]={a[i],dp2[i]};
		change(1,1,20000,i);
		ans=max(ans,dp1[i]);
	}
	cout<<ans<<"\n";
}
```
