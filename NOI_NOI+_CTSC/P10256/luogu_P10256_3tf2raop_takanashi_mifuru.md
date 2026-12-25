什么叫 std 是 ddp？

考虑先把 $x$ 抠出来写一个顺序 dp。

设 $g_i$ 表示从 $i-1$ 到 $i$ 的期望步数，$q_i=\sum_{k=x_i+1}^{i-1}g_j$，则：

$g_i=\sum_{j=0}(1-p_i)^j(1+j(1+q_i))$。

然后拆下式子发现 $g_i=\frac{q_i+1}{p_i}-q_i$，过程可以考虑自己推一下。

容易发现过程中只使用到了 $\frac{1}{p_i}$，我们设 $a_i=\frac{1}{p_i}$，则 $g_i=(q_i+1)a_i-q_i$。

看上去没什么办法，但是容易发现我们根本就不关心 $p_i$ 长啥样，只关心所有 $g$ 的和，而 $-q_i$ 这一项会使很多 $g$ 直接被抵掉，考虑 $m=0$ 的情况，容易发现此时 $q_i$ 变为前缀和，而因为 $g$ 转移项中 $-q_i$ 的存在，$q_{i+1}$ 被直接赋值为 $(q_i+1)a_i$，这个的组合意义是经典的，是所有后缀积的和。

考虑由此拓展到 $m=1$ 的情况，容易发现所有 $g$ 的和本质是维护最大的区间的 $q$，我们观察一下 $q$ 的转移路径。

![](https://pic1.imgdb.cn/item/695b67df36d37d253ed3bbb6.png)

容易发现是这样的，下面的区间因为有左端点保护，所以不会和左边发生碰撞，其余则一致。

这启发我们把 $q$ 拆为若干个点的后缀乘积，我们考虑什么时候点 $u$ 会被点 $v$ 认为是后缀的一员。

首先 $u>v$，其次必须满足 $v>x_u$，不然的话会被区间端点隔开。

容易发现问题变成了维护区间乘法与全局和，使用喜欢的数据结构维护即可。

代码中保留了两版暴力，分别是：单次暴力验证后缀和结论、单次序列 dp，感兴趣的同学可以参考一下。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int P=1e9+7;
int n,m,q;
int g[100005];
int p[100005];
int power(int x,int y=P-2){
   if(!y)return 1;
   int tmp=power(x,y>>1);
   if(y&1)return 1ll*tmp*tmp%P*x%P;
   return 1ll*tmp*tmp%P;
}
set<int> S[100005],T;
int L[100005];
vector<int> id[100005];
int sum[100005];

class SegTree{
   public:
   int Tree[100005<<2];
   int Tag[100005<<2];
   void pushup(int cur){
      Tree[cur]=Tree[cur<<1]+Tree[cur<<1|1];
      if(Tree[cur]>=P)Tree[cur]-=P;
      return;
   }
   void addtag(int cur,int lt,int rt,int val){
      Tag[cur]=1ll*Tag[cur]*val%P;
      Tree[cur]=1ll*Tree[cur]*val%P;
      return;
   }
   void pushdown(int cur,int lt,int rt){
      if(Tag[cur]==1)return;
      int mid=lt+rt>>1;
      addtag(cur<<1,lt,mid,Tag[cur]),addtag(cur<<1|1,mid+1,rt,Tag[cur]);
      Tag[cur]=1;
      return;
   }
   void build(int cur,int lt,int rt){
      Tag[cur]=1;
      if(lt==rt)return Tree[cur]=1,void();
      int mid=lt+rt>>1;
      build(cur<<1,lt,mid),build(cur<<1|1,mid+1,rt);
      pushup(cur);
      return;
   }
   void update(int cur,int lt,int rt,int qx,int qy,int val){
      if(lt>qy||rt<qx)return;
      if(lt>=qx&&rt<=qy)return addtag(cur,lt,rt,val);
      pushdown(cur,lt,rt);
      int mid=lt+rt>>1;
      update(cur<<1,lt,mid,qx,qy,val),update(cur<<1|1,mid+1,rt,qx,qy,val);
      pushup(cur);
      return;
   }
}Q;
int need[100005];
int main(){
   // freopen("ayu.in","r",stdin);
   // freopen("ayu.out","w",stdout);
   scanf("%d%d%d",&n,&m,&q);
   for(int i=1;i<=n;i++){
      int a,b;
      scanf("%d%d",&a,&b);
      p[i]=1ll*power(a)*(b)%P;
   }
   for(int i=1;i<=m;i++){
      int lt,rt;
      scanf("%d%d",&lt,&rt);
      S[rt].insert(lt);
   }
   T.insert(0);
   for(int i=n;i>=1;i--){
      for(auto tmp:S[i]){
         T.insert(tmp);
      }
      T.erase(i);
      L[i]=(*--T.end())+1;
   }
   for(int i=1;i<=n;i++){
      id[L[i]].push_back(i);
   }
   Q.build(1,1,n);
   for(int i=1;i<=n;i++)Q.update(1,1,n,L[i],i,p[i]);
   // printf("%d\n",Q.Tree[1]);
   while(q--){
       int opt;
       cin>>opt;
       if(opt==2){
           printf("%d\n",Q.Tree[1]);
           continue;
       }
      int x,a,b;
      scanf("%d%d%d",&x,&a,&b);
      Q.update(1,1,n,L[x],x,power(p[x]));
      p[x]=1ll*power(a)*b%P;
      Q.update(1,1,n,L[x],x,p[x]);
      // printf("%d\n",Q.Tree[1]);
   }//
   return 0;
   for(int i=n;i>=1;i--){
      int S=0;
      for(int j=0;j<id[i].size();j++){
         if(j){
            int now=id[i][j-1]+1;
            while(now<id[i][j]){
               S+=sum[now];
               if(S>=P)S-=P;
               now=id[now][id[now].size()-1]+1;
            }
         }//
         S=1ll*(S+1)*(p[id[i][j]])%P;
      }
      sum[i]=S;
   }
   int now=1;
   int all=0;
   while(now<=n){
      all+=sum[now];
      if(all>=P)all-=P;
      now=id[now][id[now].size()-1]+1;
   }
   printf("%d\n",all);
   // for(int i=1;i<=n;i++){
   //    printf("%d ",L[i]);
   // }
   // puts("");
   for(int i=1;i<=n;i++){
      int q=0;
      for(int j=L[i];j<i;j++){
         q+=g[j];
         if(q>=P)q-=P;//
      }
      g[i]=(1ll*(q+1)*(p[i])-q+P)%P;
   }
   int ans=0;
   for(int i=1;i<=n;i++){
      ans+=g[i];
      if(ans>=P)ans-=P;
   }
   printf("%d\n",ans);
   return 0;
}
```
