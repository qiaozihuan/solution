投三次审核给管理添麻烦了。这次应该没有格式错误了吧……

**我们坚定不移地认为线段树套线段树才是最优雅的 ~~暴力~~ 做法。**

所谓树套树，其实就是在第一层线段树的每一个节点上都开一棵线段树。本质上只是普通线段树的一种运用。这种算法思维难度极低，且代码不易写错。缺点是时空复杂度常数都比较大。

对于三维偏序问题：

我们通过排序解决掉第一维的限制。

再用第一层线段树存储第二维权值的信息。

每个线段树节点上的第二层线段树，存储“第二维权值在该节点对应区间内的元素”的第三维权值信息。

由此，我们就可以把每一个元素的加入看成一次区间查询加一次单点修改，直接在线段树上解决。

注意：在这种算法中，第一维线段树实际上没有存储任何信息，只是用来帮助把若干棵第二维线段树排成一个更大的线段树状结构。

下面来看具体的实现方法。

注意到，一棵普通的线段树需要 $O(n \log n)$ 的存储空间。如果将这样的复杂度再平方势必会炸。而实际上对于本题类似的数据规模，所有节点的第二维线段树中总共只需要存储最多（大约）$10^6$ 次数据，所以第二层的大多数空间都是浪费的。

为了避免内存超限，我们动态开点实现第二维的所有线段树即可。

对于如下操作：

- 加入一个第二维权值为 $b_i$，第三维权值为 $c_i$ 的元素。

我们要在第一层线段树上递归，直至找到一个对应区间为 $[b_i,b_i]$ 的线段树节点，然后把这个节点对应的第二维线段树上对应区间 $[c_i,c_i]$ 的节点存储的值 $+1$。

但还没完。注意到我们递归到节点 $[b_i,b_i]$ 的路径上经过的每一个线段树节点都存储了一个第二维权值区间的信息，而其中的每一个区间都包含 $b_i$ 这个值。所以 $c_i$ 要同步更新到上述所有节点的第二维线段树中。这样才能保证线段树的非叶子节点存储的信息也是正确的。

对于如下操作：

- 查询第二维权值在 $[b_l,b_r]$ 之间，第三维权值在 $[c_l,c_r]$ 之间的元素数量。

我们依旧在线段树上递归，把区间 $[b_l,b_r]$ 在线段树上拆成若干个节点对应的区间（即像普通线段树的区间查询一样），再依次在存储这些区间的节点上第二层线段树内查询 $[c_l,c_r]$ 区间内的答案，求和，即可。

将题目中输入的元素按 $a_i$ 从小到大排序，对于每一个 $i$ 查询线段树上 $[1,b_i]$，$[1,c_i]$ 区间的信息，将得到的数值对应的答案 $+1$，再把当前元素的 $b_i$、$c_i$ 信息加到线段树上。最后依次输出每一个数值对应的答案即可解决这个问题。

一些细节：

- 对于本题，还要有一个元素去重的小操作。详见代码。
- 第二维线段树的数组要开到 $2\times10^7$ 左右，我承认对空间限制仍然有点悬。但是卡卡能过。
- 更早的其他一些写树套树的题解好像都把第二层线段树改成树状数组才能卡过这道题。不知道是现在的评测机变快了还是我写的版本常数比较小，我的线段树套线段树很轻松地过了这道题。
- 关于二维线段树的区间修改，我还没有做到过需要用到区间修改的这类题目（如果有人找到的话可以告我一声）。


```cpp
#include<bits/stdc++.h>
using namespace std;
int read(){
    int x=0;
    char c=getchar();
    while(!isdigit(c)) c=getchar();
    while(isdigit(c)) x=x*10+(c-'0'),c=getchar();
    return x;
}
int n,m;
struct node{
    int x,y,z,k;
}a[200005];
bool cmp1(node a,node b){
    if(a.x!=b.x) return a.x<b.x;
    if(a.y!=b.y) return a.y<b.y;
    return a.z<b.z;
}
int rot[800005];
int ls[20000005],rs[20000005],f[20000005],top;
void update(int root,int l,int r,int k,int x){//第二层线段树修改
    if(l==r){ f[root]+=x;return; }
    int mid=(l+r)>>1;
    if(k<=mid){
        if(!ls[root]) ls[root]=++top;
        update(ls[root],l,mid,k,x);
    }
    else{
        if(!rs[root]) rs[root]=++top;
        update(rs[root],mid+1,r,k,x);
    }
    f[root]=f[ls[root]]+f[rs[root]];
}
void update1(int root,int l,int r,int p,int k,int x){//第一层线段树修改
    if(!rot[root]) rot[root]=++top;
    update(rot[root],1,m,k,x);
    if(l==r) return;
    int mid=(l+r)>>1;
    if(p<=mid) update1(root<<1,l,mid,p,k,x);
    else update1(root<<1|1,mid+1,r,p,k,x);
}
int Find(int root,int l,int r,int fl,int fr){//第二层线段树查找
    if(!root) return 0;
    if(fl<=l&&r<=fr) return f[root];
    int mid=(l+r)>>1,sum=0;
    if(fl<=mid) sum+=Find(ls[root],l,mid,fl,fr);
    if(fr>mid) sum+=Find(rs[root],mid+1,r,fl,fr);
    return sum;
}
int Find1(int root,int l,int r,int fl,int fr,int kl,int kr){//第一层线段树查找
    if(fl<=l&&r<=fr){
        if(!rot[root]) return 0;
        return Find(rot[root],1,m,kl,kr);
    }
    int mid=(l+r)>>1,sum=0;
    if(fl<=mid) sum+=Find1(root<<1,l,mid,fl,fr,kl,kr);
    if(fr>mid) sum+=Find1(root<<1|1,mid+1,r,fl,fr,kl,kr);
    return sum;
}
int f1[200005];
int main(){
    n=read(),m=read();
    for(int i=1;i<=n;i++) a[i]={read(),read(),read(),i};
    sort(a+1,a+1+n,cmp1);
    int k=1;
    for(int i=1;i<=n;i++){
        if(i<n&&a[i+1].x==a[i].x&&a[i+1].y==a[i].y&&a[i+1].z==a[i].z)
    		{ k++;continue; }
        //元素去重，三维信息完全相同的元素一次性加到树上。
        update1(1,1,m,a[i].y,a[i].z,k);
        int t=Find1(1,1,m,1,a[i].y,1,a[i].z);
        f1[t-1]+=k,k=1;
    }
    for(int i=0;i<n;i++) printf("%d\n",f1[i]);
    return 0;
}
```

其他一些可以用线段树套线段树解决的问题：
- [P3157](https://www.luogu.com.cn/problem/P3157)
- [P3755](https://www.luogu.com.cn/problem/P3755)
- [P2487](https://www.luogu.com.cn/problem/P2487)（较难）
