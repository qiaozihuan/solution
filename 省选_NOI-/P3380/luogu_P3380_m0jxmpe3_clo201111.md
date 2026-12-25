前言：这么经典的权值线段树套位置树的做法题解区似乎都没人讲到？这是理论时空复杂度最优的解法。题解区貌似有个类似思想的值域分块套分块？总之我来写一篇权值线段树套替罪羊树的。

### 分析
我相信经常学树套树的同学们一定做过 Dynamic Rankings，我们~~在小学二年级就~~学过区间树套权值线段树可以解决很多区间第 $k$ 小的问题，Dynamic Rankings 的标解之一就是如此。那么这题显然也可以用线段树套权值线段树解决，不过尽管它的时间复杂度是理论最优的两只 log，但空间复杂度却也是两只 log（内外层线段树动态开点的情况下）。有没有空间复杂度更优的做法呢？有的，众所周知，权值线段树可以算是平衡 bst 的一种，因此我们可以把权值线段树换成替罪羊树，这样空间复杂度就只剩一只 log 了，但时间复杂度呢？
1. 查询区间排名，在外层线段树中将查询的区间提取出来，用内层的替罪羊树统计小于给定数的个数，答案就和它们的和加一，时间复杂度两只 log。
2. 查询区间第 $k$ 小。线段树套权值线段树之所以能做到两只 log，是因为内层权值线段树形态是固定的（动态开点只是将部分节点不存储而已，形态还是一样的），这样在外层把区间提取出来，内层树可以把每个区间的贡献算在一起进行权值线段树二分，这样就省去了一个二分答案。但替罪羊树的形态是动态变化的，每个区间所对应的替罪羊树形态不一致，无法共同计算贡献以在树上二分，因此还要在最外层先二分答案，在二分的判定操作时再跑操作 $1$，最终求得答案。因此是三只 log 的时间复杂度！
3. 单点修改，在外层线段树包含该点节点的替罪羊树中删除原本的数，再插入修改后的数，时间复杂度两只 log。
4. 求前驱，就是第 $k$ 小中 $k$ 为区间内比指定数小的个数，结合操作 $1$ 和操作 $2$ 即可，时间复杂度三只 log。
5. 同操作 $4$，结合操作 $1$ 和操作 $2$，时间复杂度三只 log。

综上所述，该算法的时间复杂度是三只 log 的，尽管或许能在 $1$ 秒内跑完，但我们难道就甘心于此吗？

然而在冥思苦想后，我们发现如果按传统的区间树套权值线段树/替罪羊树不可能做到时间复杂度两只 log 同时空间复杂度一只 log 这样的理论最优复杂度。思路回到线段树套替罪羊树。发现瓶颈在于区间第 $k$ 小的查询，我们首先二分答案，在外层线段树上提取区间，然后再内层的替罪羊树中又相当于在树上二分走了一遍，两次二分完全是无意义的重复。因此我们转换思路，外层使用动态开点的权值线段树，内层依然使用替罪羊树，但存的不是权值而是位置。

对于题目中的操作：
1. 我们在外层权值线段树上二分，统计小于给定数值中有多少位置在给定区间中，用内层的替罪羊树统计，加一就是排名。
2. 我们在权值线段树上二分，每次二分选择的判断是左子节点在给定位置区间内的数的个数是否大于 $k$，统计个数依旧使用内层的替罪羊树。
3. 我们在权值线段树上找到原数值对应的节点，在经过的节点内层的替罪羊树中把对应位置删除，再在权值线段树上找到给定数值对应的节点，在经过的节点内层的替罪羊树上插入对应位置。
4. 同前，即第 $k$ 小中 $k$ 为区间内比指定数小的个数，结合操作 $1$ 和操作 $2$。
5. 同前，结合操作 $1$ 和操作 $2$。

重点代码：

查询区间排名（统计区间内小于给定数值的数的个数）

```cpp
int cntLess(int p,int l,int r,int x,int lt,int rt) {
  if(!p)
    return 0;
  if(l==r)
    return 0;
  int mid=(l+r)>>1;
  if(x<=mid)
    return cntLess(lchild[p],l,mid,x,lt,rt);
  else
    return cntLess(rchild[p],mid+1,r,x,lt,rt)+tr[lchild[p]].getRank(rt+1)-tr[lchild[p]].getRank(lt);
}
```

区间第 $k$ 小

```cpp
int kth(int p,int l,int r,int k,int lt,int rt) {
  if(l==r)
    return l;
  int lcnt=tr[lchild[p]].getRank(rt+1)-tr[lchild[p]].getRank(lt),mid=(l+r)>>1;
  if(k<=lcnt)
    return kth(lchild[p],l,mid,k,lt,rt);
  else
    return kth(rchild[p],mid+1,r,k-lcnt,lt,rt);
}
```

注意：为了节省空间，如果内层替罪羊树使用 `vector` 动态分配节点空间，那么每次插入时在权值线段树经过的节点上就应该 `tr[p].resize(tr[p].size()+1)` 再把位置插入替罪羊树，如果一开始就把每个节点都分配 $n$ 的空间会直接炸掉，但若替罪羊树删除用的是延迟标记删除，那么绝不应 `tr[p].resize(tr[p].size()-1)`，因为替罪羊树中的节点只是被标记删除都不一定真的删除了，否则如果那样做 RE 到死都调不出来。（我怎么知道呢，好难猜啊。）

如下：

```cpp
scapegoatTree tr[2000005];
void insert(int &p,int l,int r,int x,int idx) {
  if(!p)
    p=++cnt;
  tr[p].resize(tr[p].size()+1);
  tr[p].insert(idx);
  if(l<r) {
    int mid=(l+r)>>1;
    if(x<=mid)
      insert(lchild[p],l,mid,x,idx);
    else
      insert(rchild[p],mid+1,r,x,idx);
  }
}
void erase(int p,int l,int r,int x,int idx) {
  tr[p].erase(idx);
  if(l<r) {
    int mid=(l+r)>>1;
    if(x<=mid)
      erase(lchild[p],l,mid,x,idx);
    else
      erase(rchild[p],mid+1,r,x,idx);
  }
}
```

如下，在 `main` 中修改给定位置上的值：

```cpp
cin>>x>>v;
erase(root,0,1E08,a[x],x);
a[x]=v;
insert(root,0,1E08,v,x);
```

### AC Code

替罪羊树的 alpha 取 $0.72$。

```cpp
#include<iostream>
#include<stdlib.h>
#include<algorithm>
#include<string.h>
#include<numeric>
#include<math.h>
#include<vector>
#include<cstdbool>
#include<set>
#include<queue>
#define INF 0x3F3F3F3F
using namespace std;
double alpha=0.72;
class scapegoatTree {
protected:
  struct node {
    int data,lchild,rchild,cntsize,cnt,size;
  };
  int rt,cnt,active,cntTmp;
  vector<node> tree;
  vector<int> tmp;
  int newNode(int v) {
    int p=++cnt;
    tree[p].data=v;
    tree[p].lchild=tree[p].rchild=0;
    tree[p].size=tree[p].cntsize=tree[p].cnt=1;
    active++;
    return p;
  }
  void update(int p) {
    tree[p].cntsize=tree[tree[p].lchild].cntsize+tree[tree[p].rchild].cntsize+1;
    tree[p].size=tree[tree[p].lchild].size+tree[tree[p].rchild].size+tree[p].cnt;
  }
  void flattern(int p) {
    if(p) {
      flattern(tree[p].lchild);
      if(tree[p].cnt)
        tmp[cntTmp++]=p;
      flattern(tree[p].rchild);
	}
  }
  int build(int l,int r) {
    if(l<=r) {
      int mid=(l+r)>>1;
      int p=tmp[mid];
      tree[p].lchild=build(l,mid-1);
      tree[p].rchild=build(mid+1,r);
      update(p);
      return p;
	}
	return 0;
  }
  void rebuild(int &p) {
    cntTmp=0;
    flattern(p);
    p=build(0,cntTmp-1);
  }
  _Bool insert(int &p,int v,int dep) {
    _Bool check=0;
    if(tree[p].data==v && tree[p].cnt) {
      tree[p].cnt++;
      update(p);
      return 0;
	}
    if(p==0) {
      p=newNode(v);
      check=(dep>log(tree[rt].cntsize+1)/log(1/alpha));
	}
	if(tree[p].data==v) {
	  if(tree[p].cnt==0) {
	    active++;
	    tree[p].cnt++;
	  }
	}
	else
	if(v<tree[p].data)
	  check=insert(tree[p].lchild,v,dep+1);
	else
	  check=insert(tree[p].rchild,v,dep+1);
	update(p);
	if(check && (tree[tree[p].lchild].size>alpha*tree[p].size or tree[tree[p].rchild].size>alpha*tree[p].size)) {
	  rebuild(p);
	  return 0;
	}
    return check;
  }
  _Bool erase(int p,int v) {
    if(p==0)
      return 0;
    _Bool res;
    if(tree[p].data==v) {
      if(tree[p].cnt) {
        --tree[p].cnt;
        if(tree[p].cnt==0)
          --active;
        res=true;
	  }
      else
        res=0;
	}
	else
	if(v<tree[p].data)
	  res=erase(tree[p].lchild,v);
	else
	  res=erase(tree[p].rchild,v);
	update(p);
	return res;
  }
  int getDataByRank(int p,int rank) {
    if(p==0)
      return INF;
    if(tree[tree[p].lchild].size>=rank)
      return getDataByRank(tree[p].lchild,rank);
	else
	if(tree[tree[p].lchild].size+tree[p].cnt>=rank)
	  return tree[p].data;
	else
	  return getDataByRank(tree[p].rchild,rank-tree[tree[p].lchild].size-tree[p].cnt);
  }
public:
  void resize(int size) {
    tmp.resize(size+1);
    tree.resize(size+1);
  }
  int size() {
    return tree.size()-1;
  }
  scapegoatTree():rt(0),cnt(0),active(0),cntTmp(0),tmp(1),tree(1) {}
  void insert(int v) {
    insert(rt,v,0);
  }
  _Bool erase(int v) {
    _Bool res=erase(rt,v);
    if(active==0)
      rt=0;
    else
    if(res && active<tree[rt].cntsize*alpha)
      rebuild(rt);
    return res;
  }
  int getDataByRank(int rank) {
    return getDataByRank(rt,rank);
  }
  int getRank(int v) {
    int rank=0,p=rt;
    while(p && tree[p].data!=v) {
      if(v<tree[p].data)
        p=tree[p].lchild;
      else {
        rank=rank+tree[tree[p].lchild].size+tree[p].cnt;
        p=tree[p].rchild;
	  }
	}
	rank=rank+tree[tree[p].lchild].size+1;
	return rank;
  }
};
int n,m,opt,l,r,x,v,k,root,cnt;
int a[50005],lchild[2000005],rchild[2000005];
scapegoatTree tr[2000005];
void insert(int &p,int l,int r,int x,int idx) {
  if(!p)
    p=++cnt;
  tr[p].resize(tr[p].size()+1);
  tr[p].insert(idx);
  if(l<r) {
    int mid=(l+r)>>1;
    if(x<=mid)
      insert(lchild[p],l,mid,x,idx);
    else
      insert(rchild[p],mid+1,r,x,idx);
  }
}
void erase(int p,int l,int r,int x,int idx) {
  tr[p].erase(idx);
  if(l<r) {
    int mid=(l+r)>>1;
    if(x<=mid)
      erase(lchild[p],l,mid,x,idx);
    else
      erase(rchild[p],mid+1,r,x,idx);
  }
}
int cntLess(int p,int l,int r,int x,int lt,int rt) {
  if(!p)
    return 0;
  if(l==r)
    return 0;
  int mid=(l+r)>>1;
  if(x<=mid)
    return cntLess(lchild[p],l,mid,x,lt,rt);
  else
    return cntLess(rchild[p],mid+1,r,x,lt,rt)+tr[lchild[p]].getRank(rt+1)-tr[lchild[p]].getRank(lt);
}
int kth(int p,int l,int r,int k,int lt,int rt) {
  if(l==r)
    return l;
  int lcnt=tr[lchild[p]].getRank(rt+1)-tr[lchild[p]].getRank(lt),mid=(l+r)>>1;
  if(k<=lcnt)
    return kth(lchild[p],l,mid,k,lt,rt);
  else
    return kth(rchild[p],mid+1,r,k-lcnt,lt,rt);
}
int main() {
  ios::sync_with_stdio(0);
  cout.tie(0);
  cin>>n>>m;
  for(int i=1;i<=n;i++) {
    cin>>a[i];
    insert(root,0,1E08,a[i],i);
  }
  for(int i=1,rank;i<=m;i++) {
    cin>>opt;
    switch(opt) {
    case 1:
      cin>>l>>r>>v;
      cout<<cntLess(root,0,1E08,v,l,r)+1<<'\n';
      break;
    case 2:
      cin>>l>>r>>k;
      cout<<kth(root,0,1E08,k,l,r)<<'\n';
      break;
    case 3:
      cin>>x>>v;
      erase(root,0,1E08,a[x],x);
      a[x]=v;
      insert(root,0,1E08,v,x);
      break;
    case 4:
      cin>>l>>r>>v;
      rank=cntLess(root,0,1E08,v,l,r);
      if(rank==0)
        cout<<-2147483647;
      else
        cout<<kth(root,0,1E08,rank,l,r);
      cout<<'\n';
      break;
    case 5:
      cin>>l>>r>>v;
      rank=cntLess(root,0,1E08,v+1,l,r)+1;
      if(rank>r-l+1)
        cout<<2147483647;
      else
        cout<<kth(root,0,1E08,rank,l,r);
      cout<<'\n';
	  break;
	}
  }
}

```

[loj AC 记录](https://loj.ac/s/2509020)
