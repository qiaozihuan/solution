# 主席树
## 简介
即可持久化线段树。~~明明可持久化数据结构有很多，但就它名字不一样~~。关于它名字的由来，读者可以自行上网查询。~~吃枣药丸~~。
## 功能
它可以解决历史版本修改查询问题。具体地，它可以支持以下操作：
- 选定某个历史版本的线段树，对其进行修改或者查询。

这么说可能有点难以理解，其实就是可以以较低的空间复杂度保存每一次修改前的信息，以便于查询。
## 原理和复杂度分析
首先来看最朴素的写法，即对于每一个历史版本，开一棵完整的线段树进行表示。如图：

![朴素主席树](https://cdn.luogu.com.cn/upload/image_hosting/l4a2fkp0.png)

其中 $root_i$ 表示第 $i$ 个版本对应的线段树根节点编号。

假设有 $m$ 个版本，那么空间复杂度为 $O(mn\log n)$，显然这样会浪费大量的空间。我们假设第二次修改修改了第四个叶子节点的信息，那么两个主席树本质不同的节点如下图红色节点所示：

![主席树本质不同节点](https://cdn.luogu.com.cn/upload/image_hosting/9g9isaoy.png)

显然白色节点没有必要新建。那么我们可不可以将两棵树合二为一呢？当然是可以的。如下图所示，蓝色节点为新建节点：

![主席树](https://cdn.luogu.com.cn/upload/image_hosting/ukxvjtu0.png)

即让两棵树共用相同的儿子。我们每次只新建修改路径上的节点，其余节点与上一个版本共用，这样每次修改至多增加 $\log n$ 个节点，那么总的空间复杂度就是 $O(n\log n+m\log n)$。查询只需要找到对应版本的根节点，然后正常向下查询即可，显然单次查询复杂度 $O(\log n)$。
## 正确性分析
首先证明新建版本不会影响之前版本信息。由于我们只对新建的节点进行修改，对于之前的版本没有进行任何修改，所以如果是查询之前版本的信息，那么该到哪一个节点并没有影响。

然后证明查询时不会查询到错误版本。当我们向下查询时，如果是新建的节点，那么自然是当前版本的信息没错。如果是共用的节点，那么说明对于共用这个节点的几个版本来说，此节点维护的信息都是一样的，那么显然是正确的。
## 实现
以下以权值线段树的基本操作为例。
### 修改
对于修改操作，先在要求的版本上进行向下递归，每递归到一个节点，就先新建一个节点，然后复制原节点的所有信息。对于需要修改的一个儿子，递归即可。返回时进行 `push_up`，同时将当前节点编号返回，以便于更新父亲的儿子。
#### 代码
示例中为一棵权值线段树，维护的是值域元素数量。
```cpp
inline void push_up(ll id){
	tr[id].sum=tr[tr[id].ls].sum+tr[tr[id].rs].sum;
}
ll add(ll id,ll l,ll r,ll x){//加入一个大小为x的数 
	ll idd=++cnt;//新的编号
	tr[idd].ls=tr[id].ls;
	tr[idd].rs=tr[id].rs;
	tr[idd].sum=tr[id].sum;
	if(l==r){
		tr[idd].sum++;
		return idd;
	}
	if(x<=mid){
		tr[idd].ls=add(tr[idd].ls,l,mid,x);
	}
	else{
		tr[idd].rs=add(tr[idd].rs,mid+1,r,x);
	}
	push_up(idd);
	return idd;//返回当前节点编号以更新父亲儿子
}
int main(){
    root[new_tree]=add(root[old_tree],1,N,x);
}
```
### 查询
如果要查询历史版本第 $k$ 小，那么只需要正常向下递归查询即可。（注意这并不是本题要求的查询）
#### 代码
```cpp
ll query(ll id,ll l,ll r,ll k){
	if(l==r)return l;
	if(k<=tr[tr[id].ls].sum){
		return query(tr[id].ls,l,mid,k);
	}else{
		return query(tr[id].rs,mid+1,r,k-tr[tr[id].ls].sum);
	}
}
```
# 本题解法
将序列的每一个前缀视为一个版本，开一棵主席树，节点维护值域元素数。如果查询区间 $[l,r]$ 的第 $k$ 小，那么就找到版本 $r$ 和版本 $l-1$，将两树对应位置的元素数相减，即可得到该区间对应的版本。

具体实现时，只把向下递归搜索到的节点相减，以节约时间。开始时可以先建一棵空树，以应对 $l-1=0$ 的情况。由于本题值域较大，所以需要进行离散化。
# 代码
只放关键部分。
```cpp
ll qu(ll u,ll v,ll l,ll r,ll k){//区间第k小，u初始时为root[l-1]，v初始时为root[r]
	if(l==r){
		return l;
	}
	ll zuo=tr[tr[u].ls].sum,you=tr[tr[v].ls].sum;
	ll now=you-zuo;
	if(now>=k){
		return qu(tr[u].ls,tr[v].ls,l,mid,k);
	} 
	else{
		return qu(tr[u].rs,tr[v].rs,mid+1,r,k-now);
	}
}
```
# 结语
主席树是可持久化数据结构中比较简单的一个。其他可持久化数据结构的思路与主席树没有太大区别，学懂主席树，再学其他可持久化数据结构可以事半功倍。
