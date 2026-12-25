大家好，我是一个离线算法爱好者，所以我用**带修莫队**过了这道题。

带修莫队和值域分块结合是很经典的运用，如果没有见过的话，可以去做一下以下几个题目：P4867，P4396，P3730。

以下的讲解默认你会**查询 $x$ 在区间 $[l,r]$ 的排名**和**查询区间 $[l,r]$ 的第 $k$ 小**，即这道题的询问 $1$ 和询问 $2$。

---

我们发现题目是不强制在线的，而带修莫对的 $O(n^{\frac 5 3})$ 在这道题中是看起来很有前途的，因为时限很宽裕。

所以我们思考如何用值域分块求出前驱和后继。

注意：下文中，定义 $x$ 的排名代表“小于等于 $x$ 的数的数量之和”。

求前驱，考虑先求出 $x-1$ 的排名，设其为 $tmp$，随后我们可以认为 $x$ 的排名为 $tmp+1$。

若 $tmp$ 的排名不为 $0$，则有解，直接查询排名为 $tmp$ 的数值大小即可。

求后继是类似的，考虑求出 $x$ 的排名，将其加上 $1$，设其为 $tmp$，随后我们可以认为 $x$ 的排名为 $tmp-1$。

若 $tmp$ 的排名没有超过总共的数的数量，则有解，直接查询排名为 $tmp$ 的数值大小即可。

---

随后可以写出值域分块部分。

:::success[值域分块]
```cpp
struct Val_Block{//值域分块
    static const int P=640;
    int a[K],belong[K],sum[P],st[P],ed[P],block,num;
    /*
    block 记录块长，num 记录块数
    st 和 ed 记录每一块的起点 & 终点
    */

    inline void init(int n){
        block=(int)sqrt(n);num=n/block;
        for(int i=1;i<=n;i++){
            belong[i]=i/block;ed[belong[i]]=i;
            if(st[belong[i]]==0) st[belong[i]]=i;
        }
    }

    inline void add(int x){a[x]++;sum[belong[x]]++;}
    inline void del(int x){a[x]--;sum[belong[x]]--;}

    inline int ask1(int x){//查询 x 的排名
        int ans=0;
        for(int i=0;i<belong[x];i++) ans+=sum[i];//前面的整块
        for(int i=st[belong[x]];i<=x;i++) ans+=a[i];//当前块
        return ans;
    }

    inline int ask2(int k){//查询第 k 名
        int id=-1;
        for(int i=0;i<=num;i++){
            if(k>sum[i]) k-=sum[i];
            else{id=i;break;}
        }
        if(id==-1) return -1;
        for(int i=st[id];i<=ed[id];i++){
            if(k>a[i]) k-=a[i];
            else return i;
        }
    }

    inline int ask3(int x){//查询 x 的前驱
        int tmp=ask1(x-1);//查询 x-1 的排名，随后我们可以认为 x 的排名为 tmp+1
        if(tmp==0) return -2147483647;//不存在前驱
        return ask2(tmp);//否则询问对应位置
    }

    inline int ask4(int x){//查询 x 的后继
        int tmp=ask1(x)+1,sumx=0;//查询 x 的排名+1，随后我们可以认为 x 的排名为 tmp-1
        for(int i=0;i<=num;i++) sumx+=sum[i];//得到当前总共有多少数
        if(sumx<tmp) return 2147483647;//不存在后继
        return ask2(tmp);//否则询问对应位置
    }
}Block;
```
:::

这里注意，在 `init` 的时候需要多处理几位，否则求后继的时候可能会有问题。

另外，这道题需要离散化，因此我们需要把操作离线下来，先将数值离散化再处理。

所以写的会稍微长一点，但是应该不会出错，不会很难写。

:::success[代码]
```cpp
//belong=莫队(3bjqi300)
#include<bits/stdc++.h>
using namespace std;

const int N=2e5+5,K=4e5+10;
struct item{int op,l,r,k;}now[N];
struct node{int id,last,now;}b[N];
struct edge{int op,l,r,k,tim,id;}c[N];
int a[N],A[K],AA[N],belong[N],ans[N],tim,cnt,l=1,r=0,t=0;
struct Val_Block{//值域分块
    static const int P=640;
    int a[K],belong[K],sum[P],st[P],ed[P],block,num;
    /*
    block 记录块长，num 记录块数
    st 和 ed 记录每一块的起点 & 终点
    */

    inline void init(int n){
        block=(int)sqrt(n);num=n/block;
        for(int i=1;i<=n;i++){
            belong[i]=i/block;ed[belong[i]]=i;
            if(st[belong[i]]==0) st[belong[i]]=i;
        }
    }

    inline void add(int x){a[x]++;sum[belong[x]]++;}
    inline void del(int x){a[x]--;sum[belong[x]]--;}

    inline int ask1(int x){//查询 x 的排名
        int ans=0;
        for(int i=0;i<belong[x];i++) ans+=sum[i];//前面的整块
        for(int i=st[belong[x]];i<=x;i++) ans+=a[i];//当前块
        return ans;
    }

    inline int ask2(int k){//查询第 k 名
        int id=-1;
        for(int i=0;i<=num;i++){
            if(k>sum[i]) k-=sum[i];
            else{id=i;break;}
        }
        if(id==-1) return -1;
        for(int i=st[id];i<=ed[id];i++){
            if(k>a[i]) k-=a[i];
            else return i;
        }
    }

    inline int ask3(int x){//查询 x 的前驱
        int tmp=ask1(x-1);//查询 x-1 的排名，随后我们可以认为 x 的排名为 tmp+1
        if(tmp==0) return -2147483647;//不存在前驱
        return ask2(tmp);//否则询问对应位置
    }

    inline int ask4(int x){//查询 x 的后继
        int tmp=ask1(x)+1,sumx=0;//查询 x 的排名+1，随后我们可以认为 x 的排名为 tmp-1
        for(int i=0;i<=num;i++) sumx+=sum[i];//得到当前总共有多少数
        if(sumx<tmp) return 2147483647;//不存在后继
        return ask2(tmp);//否则询问对应位置
    }
}Block;
/*
A 用于离散化，AA 用来处理修改
tim 记录修改的数量，cnt 记录查询的数量
b 是修改，c 是查询，now 离线处理信息，保证离散化
*/

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f;
}

inline bool operator < (edge x,edge y){
    if(belong[x.l]!=belong[y.l]) return belong[x.l]<belong[y.l];
    if(belong[x.r]!=belong[y.r]) return belong[x.r]<belong[y.r];
    return ((belong[x.r])?(x.tim<y.tim):(x.tim>y.tim)); 
}

inline void query(int tim){//进行第 tim 次修改
    if(l<=b[tim].id && b[tim].id<=r) Block.del(b[tim].last);//在当前区间内，清理掉旧的
    a[b[tim].id]=b[tim].now;
    if(l<=b[tim].id && b[tim].id<=r) Block.add(b[tim].now);//在当前区间内，放入新的
}

inline void clear(int tim){//撤销第 tim 次修改
    if(l<=b[tim].id && b[tim].id<=r) Block.del(b[tim].now);//在当前区间内，清理掉旧的
    a[b[tim].id]=b[tim].last;
    if(l<=b[tim].id && b[tim].id<=r) Block.add(b[tim].last);//在当前区间内，放入新的
}

int main(){
    int n,m;cin>>n>>m;int block=3500,tmp=n;//tmp 用来离散化
    for(int i=1;i<=n;i++) a[i]=read(),A[i]=a[i];
    for(int i=1;i<=n;i++) belong[i]=i/block;
    //离散化，初始化值域分块
    for(int i=1;i<=m;i++){
        now[i].op=read();
        if(now[i].op==1){
            now[i].l=read();now[i].r=read();
            now[i].k=read();A[++tmp]=now[i].k;
        }else if(now[i].op==2){
            now[i].l=read();now[i].r=read();
            now[i].k=read();
        }else if(now[i].op==3){
            now[i].l=read(),now[i].k=read();
            A[++tmp]=now[i].k;
        }else if(now[i].op==4){
            now[i].l=read();now[i].r=read();
            now[i].k=read();A[++tmp]=now[i].k;
        }else{
            now[i].l=read();now[i].r=read();
            now[i].k=read();A[++tmp]=now[i].k;
        }
    }
    sort(A+1,A+tmp+1);int len=unique(A+1,A+tmp+1)-A-1;Block.init(len+5);//加 5 防止查询后继中访问空节点
    for(int i=1;i<=n;i++) a[i]=AA[i]=lower_bound(A+1,A+len+1,a[i])-A;//离散化
    for(int i=1;i<=m;i++){
        if(now[i].op==1){//查询 1
            now[i].k=lower_bound(A+1,A+len+1,now[i].k)-A;
            c[++cnt]={1,now[i].l,now[i].r,now[i].k,tim,cnt};
        }else if(now[i].op==2){//查询 2
            c[++cnt]={2,now[i].l,now[i].r,now[i].k,tim,cnt};
        }else if(now[i].op==3){//修改
            now[i].k=lower_bound(A+1,A+len+1,now[i].k)-A;
            b[++tim]={now[i].l,AA[now[i].l],now[i].k};AA[now[i].l]=now[i].k;
        }else if(now[i].op==4){//查询 3
            now[i].k=lower_bound(A+1,A+len+1,now[i].k)-A;
            c[++cnt]={3,now[i].l,now[i].r,now[i].k,tim,cnt};
        }else{//查询 4
            now[i].k=lower_bound(A+1,A+len+1,now[i].k)-A;
            c[++cnt]={4,now[i].l,now[i].r,now[i].k,tim,cnt};
        }
    }
    //进行带修莫队，注意查询的 op 为 1/2/3/4，而不是 1/2/4/5
    m=cnt;sort(c+1,c+m+1);
    for(int i=1;i<=m;i++){
        while(t<c[i].tim) t++,query(t);
        while(t>c[i].tim) clear(t),t--;
        while(l>c[i].l) l--,Block.add(a[l]);
        while(r<c[i].r) r++,Block.add(a[r]);
        while(l<c[i].l) Block.del(a[l]),l++;
        while(r>c[i].r) Block.del(a[r]),r--;
        //查询对应答案，注意查询的 op 为 2/3/4 时要还原信息
        if(c[i].op==1) ans[c[i].id]=Block.ask1(c[i].k-1)+1;//注意此处定义为严格比它小的元素个数加一
        if(c[i].op==2) ans[c[i].id]=A[Block.ask2(c[i].k)];
        if(c[i].op==3) ans[c[i].id]=((Block.ask3(c[i].k)==-2147483647)?(-2147483647):(A[Block.ask3(c[i].k)]));//需要特判是否还原
        if(c[i].op==4) ans[c[i].id]=((Block.ask4(c[i].k)==2147483647)?(2147483647):(A[Block.ask4(c[i].k)]));//需要特判是否还原
    }
    for(int i=1;i<=m;i++) cout<<ans[i]<<"\n";
    return 0;
}
```
:::
