## 题意

给出 $n$ 个线段，求选出线段子集的方案数，其中红色线段与蓝色线段两两不相交。

## 分析

显然是 DP，但是这里提供一个不一样的思路。

### 状态

考虑从左到右扫描所有的 $l$，设当前扫描到了某条线段，其右端点为 $x$。考虑在扫描的过程中选择线段。

我们称一个线段是活跃的当且仅当：

1. 它被选中了；
3. 与当前线段颜色相同。
2. 它的右端点 $\ge x$；

这是非常好的性质，所以我们不需要记录过多的信息，只要记录：

1. 当前是否有活跃的线段；
2. 如果有，它们是什么颜色；
3. 当前最大的右端点是多少。

到这里我们的状态就呼之欲出：

- $none$，表示当前没有选任何线段的方案数；
- $f_{0/1,x}$ 当前活跃线段的右端点最大值是 $x$，颜色是 $0/1$ 的方案数。

因为这里的状态只和右端点 $r$ 有关，所以可以把 $r$ 离散化。

### 转移

设现在加入了一个 $[l,r]$ 的线段，颜色为 $c$。

按照以下顺序转移：

1. 清空不再活跃的状态。

   因为我们是按照左端点从小到大扫描，所以所有右端点 $<l$ 的线段都不再活跃，把它们的方案数加入 $none$ 后清空即可。

2. 转移从 $none$ 来的状态。

   直接将 $f_{c,r}$ 加上 $none$ 即可。

3. 转移所有右端点在 $[l,r]$ 之间的状态。

   显然加入后所有活跃线段的右端点最大值是 $r$，将 $f_{c,r}$ 加上 $\sum_{i\in[l,r]}f_{c,i}$ 即可。

4. 转移所有右端点 $>r$ 的状态。

   显然加入后这些状态的右端点不变，所以将所有右端点 $>r$ 的状态的方案数 $\times2$ 即可。

   注意这里可能会有人认为右端点 $=r$ 的情况也要 $\times2$，但是其实在步骤 3 中我们已经算过了这种情况了，这里再算的话会重复计算。

### 优化

直接暴力转移显然是过不了的，考虑优化。

注意到这里的转移都是区间修改和区间查询，不难发现线段树可以解决。

那么我们需要一个支持以下操作的线段树：

1. 区间求和。
2. 区间清零，这个可以用区间 $\times0$ 实现。
3. 单点加。
4. 区间乘。

可以把 [线段树 2](https://www.luogu.com.cn/problem/P3373) 的代码直接搬过来。

## code

```cpp
//省略了缺省源
int n,l,r,c,sum[2][400005],mul[2][400005],none;
vector<tuple<int,int,int>> seg;
vector<int> ri;
void pdn(int fl,int i,int l,int r){
	int mid=l+r>>1;
	(mul[fl][i<<1]*=mul[fl][i])%=mod3;
	(sum[fl][i<<1]*=mul[fl][i])%=mod3;
	(mul[fl][i<<1|1]*=mul[fl][i])%=mod3;
	(sum[fl][i<<1|1]*=mul[fl][i])%=mod3;
	mul[fl][i]=1;
}
int qry(int fl,int i,int ql,int qr,int l,int r){
	if(ql<=l&&r<=qr){
		return sum[fl][i];
	}
	int mid=l+r>>1,ans=0;
	pdn(fl,i,l,r);
	if(ql<=mid){
		ans+=qry(fl,i<<1,ql,qr,l,mid);
	}
	if(qr>mid){
		ans+=qry(fl,i<<1|1,ql,qr,mid+1,r);
	}
	return ans%mod3;
}
void upd(int fl,int i,int p,int l,int r,int k){
	if(l==r){
		(sum[fl][i]+=k)%=mod3;
		return;
	}
	int mid=l+r>>1;
	pdn(fl,i,l,r);
	if(p<=mid){
		upd(fl,i<<1,p,l,mid,k);
	}else{
		upd(fl,i<<1|1,p,mid+1,r,k);
	}
	sum[fl][i]=(sum[fl][i<<1]+sum[fl][i<<1|1])%mod3;
}
void mult(int fl,int i,int ql,int qr,int l,int r,int k){
	if(ql<=l&&r<=qr){
		(sum[fl][i]*=k)%=mod3;
		(mul[fl][i]*=k)%=mod3;
		return;
	}
	int mid=l+r>>1;
	pdn(fl,i,l,r);
	if(ql<=mid){
		mult(fl,i<<1,ql,qr,l,mid,k);
	}
	if(qr>mid){
		mult(fl,i<<1|1,ql,qr,mid+1,r,k);
	}
	sum[fl][i]=(sum[fl][i<<1]+sum[fl][i<<1|1])%mod3;
}
void MAIN(int CASE){
	cin>>n;
	seg.clear();
	ri.clear();
	ff(i,0,n){
		cin>>l>>r>>c;
		seg.emplace_back(l,r,c);
		ri.push_back(r);
		sum[0][i*4]=sum[0][i*4+1]=sum[0][i*4+2]=sum[0][i*4+3]=sum[1][i*4]=sum[1][i*4+1]=sum[1][i*4+2]=sum[1][i*4+3]=0;
		mul[0][i*4]=mul[0][i*4+1]=mul[0][i*4+2]=mul[0][i*4+3]=mul[1][i*4]=mul[1][i*4+1]=mul[1][i*4+2]=mul[1][i*4+3]=1;
	}
	none=1;
	sort(seg.begin(),seg.end());
	sort(ri.begin(),ri.end());
	ri.erase(unique(ri.begin(),ri.end()),ri.end());
	fe(seg,[l,r,c]){
		int lp=lower_bound(ri.begin(),ri.end(),l)-ri.begin();
		if(lp>0){
			(none+=qry(1,1,0,lp-1,0,ri.size()-1)+qry(0,1,0,lp-1,0,ri.size()-1))%=mod3;
			mult(0,1,0,lp-1,0,ri.size()-1,0);
			mult(1,1,0,lp-1,0,ri.size()-1,0);
		}
		int rp=lower_bound(ri.begin(),ri.end(),r)-ri.begin(),s=qry(c,1,lp,rp,0,ri.size()-1);
		upd(c,1,rp,0,ri.size()-1,(s+none)%mod3);
		if(rp+1<ri.size()){
			mult(c,1,rp+1,ri.size()-1,0,ri.size()-1,2);
		}
	}
	cout<<(none+sum[0][1]+sum[1][1])%mod3<<'\n';
}
```
