## 暴力做法

我们可以通过维护一个栈，预处理所有点的度，然后将度数为 $1$ 的点入栈，保持栈顶到栈底编号单调递增。

同时找它最小的与它连接的点（它的父亲编号 $<$ 它的左儿子编号 $<$ 它的右儿子编号）加入 Prüfer 序列，然后为当前编号处理后事，这里注意：如果处理后有新的点度数为 $1$ 了要将它入栈。

随后查询时加上编号即可。

### 代码

```cpp
#include<iostream>
const int MX=(1<<22);// 再大就爆了！
int pf[MX],stk[MX],dr[MX],top=0,tot=0;
struct tt{
    int fa,ls,rs;
}tr[MX];
int main(){
    int n,q;
    std::cin>>n>>q;
    int cnt=(1<<n)-1;
    dr[1]=2;
    for(int i=cnt;i>=(1<<(n-1));i--){
        dr[i]=1;
        stk[++top]=i;
    }
    for(int i=2;i<(1<<(n-1));i++){
        dr[i]=3;
    }
    for(int i=1;i<=cnt;i++){
        tr[i].fa=i/2;
        if((i<<1)>cnt)continue;
        else{
            tr[i].ls=(i<<1);
            tr[i].rs=((i<<1)+1);
        }
    }
    while(top&&cnt>2){
        int u=stk[top];
        top--;
        if(tr[u].fa){
            if(u%2==0)tr[tr[u].fa].ls=0;
            else tr[tr[u].fa].rs=0;
            u=tr[u].fa;
        }else if(tr[u].ls){
            tr[tr[u].ls].fa=0;
            u=tr[u].ls;
        }else{
            tr[tr[u].rs].fa=0;
            u=tr[u].rs;
        }
        cnt--;
        dr[u]--;
        pf[++tot]=u;
        if(dr[u]==1)stk[++top]=u;
    }
    while(q--){
        long long ans=0;
        int k,d,m;
        std::cin>>k>>d>>m;
        for(int i=0;i<m;i++)ans+=pf[k+i*d];
        std::cout<<ans<<"\n";
    }
    return 0;
}
```

## 优化

我们观察发现：Prüfer 序列等于满二叉树的后序遍历，且可以设阈值 $x = n / 2$。

深度 $\le x$ 预处理直接查询；深度 $> x$ 时暴力搜索递归。这样可以做到 $O(2^{n/2})$ 的时间复杂度。

后序遍历深度 $\le x$ 的子树，用前缀和数组 $sum$ 构建间隔为 $d$ 的前缀和：

$sum_{st}$ 表示父节点编号；

$cnt_{st}$ 表示该位置对应的权值；

 $sum_{st} \leftarrow sum_{st} + sum_{st-d}$，实现间隔为 $d$ 的前缀和。

递归遍历深度 $>x$ 的部分：

1. 处理左右子树，到达阈值时直接查询

2. 处理“左子树根输出”这个特殊节点

3. 每次判断当前节点位置是否在公差为 $d$ 的等差数列中，在就累加。

注意当 $k>d$ 时要减去查询区间 $k-d$ 的值。

复杂度 $O(q \times 2^{n/2})$。

### 代码

```cpp
#include<iostream>
#include<algorithm>
#define int long long
const int N=(1<<16);
int n,nn,l,q;
int st;
int sum[N],cnt[N];
void build(int dep,int rt,int d){
    if(dep>1)build(dep-1,rt<<1,d);
    if(dep>1)build(dep-1,rt<<1|1,d);
    st++;
    sum[st]=rt>>1;
    cnt[st]=nn!=dep?1LL<<(nn-dep-1):0;
    if(st>d){
        sum[st]+=sum[st-d];
        cnt[st]+=cnt[st-d];
    }
}
int gts(int rt,int siz,int right,int d){
    if(right>siz+l){
        right-=(right-siz-l-1)/d*d+d;
    }
    right=std::max(0LL,right-siz);
    return sum[right]+cnt[right]*rt;
}
int qry1(int rt,int dep,int right,int siz,int d){
    if(!dep)return 0;
    if(dep==nn){
        int ans=gts(rt,siz,right,d);
        if((siz+(1LL<<dep)-1)%d==right%d&&siz+(1LL<<dep)-1<=right){
            ans+=(rt>>1);
        }
        return ans;
    }
    int ans=qry1((rt<<1)|1,dep-1,right,siz+(1LL<<(dep-1))-1,d)+qry1(rt<<1,dep-1,right,siz,d);
    if((siz+(1LL<<dep)-1)%d==right%d&&siz+(1LL<<dep)-1<=right){
        ans+=(rt>>1);
    }
    return ans;
}
int qry(int rt,int dep,int right,int siz,int d){
    siz+=(1LL<<(dep-1));
    if(dep==1)return 0;
    int ans=qry1(rt<<1,dep-1,right,siz-(1LL<<(dep-1)),d)+qry(rt<<1|1,dep-1,right,siz,d);
    if(dep>1&&siz%d==right%d&&siz<=right){
        ans+=(rt<<1)|1;
    }
    return ans;
}
signed main(){
    std::ios::sync_with_stdio(0);
    std::cin.tie(0),std::cout.tie(0);
    std::cin>>n>>q;
    nn=n>>1;
    l=(1LL<<nn)-1;
    while(q--){
        int k,d,m;
        std::cin>>k>>d>>m;
        st=0;
        build(nn,0,d);
        int ans=qry(1,n,k+(m-1)*d,0,d);
        if(k>d)ans-=qry(1,n,k-d,0,d);
        std::cout<<ans<<"\n";
    }
    return 0;
}
```
