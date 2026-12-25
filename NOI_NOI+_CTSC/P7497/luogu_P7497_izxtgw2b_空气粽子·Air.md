发现前两个操作都是模板内容，直接维护两个懒标记下传即可，注意优先级是先乘后加。  
然后我们发现这个操作三似乎不好搞，但是我们可以发现把操作三拆成封锁和解封两部分，保存每次操作后要解封的信息即可。  
那么我们维护这些东西：  
```cpp
struct node
{
    int l,r,n,tag1,tag2,len,pas;
    //l是节点的l信息，r是节点的r信息，可以不存。
    //n是节点覆盖区域的累加和，tag1是加法标记，tag2是乘法标记。
    //len是区间没被封锁的长度，pas是这个节点有没有被封锁。
}
```
但是写到```push_down```时，我们发现无法维护乘法标记的下传。即使我们不给已经被封锁的子节点下传信息，还是会面临这个问题。因为子节点不一定都被封上了，有可能只有一个被封上了。  
说人话，就是已经被封锁的所有区间**不一定完全包含正在被下传标记的节点的全部。**  
那么怎么办呢？发现乘法标记只需要没被封上的**元素和**，但是原来的元素和又不能丢。于是：
```cpp
struct node
{
    int l,r,n1,n2,tag1,tag2,len,pas;
    //把原来存节点覆盖区域的累加和掰成两个变量，n1代表未被封锁区域的累加和，n2代表已被封锁区域的累加和。
}
```
那既然定义明确了，```push_up```和```build```函数就很好写了。
```cpp
void push_up(int p)
{
    if(t[p].pas>0) return ;//节点被封了，不能上传。
    t[p].n1=(t[p*2].n1+t[p*2+1].n1)%mod;
    t[p].n2=(t[p*2].n2+t[p*2+1].n2)%mod;
    t[p].len=t[p*2].len+t[p*2+1].len;
}
void build(int p,int l,int r)
{
    t[p].l=l;t[p].r=r;t[p].tag1=0;t[p].tag2=1;t[p].pas=0;t[p].n2=0;//初始化。
    if(l==r)
    {
        t[p].n1=a[l];//一开始没被封锁。
        t[p].len=1;//叶子节点长度为1.
        return ;
    }
    int mid=l+r>>1;
    build(p*2,l,mid);build(p*2+1,mid+1,r);
    push_up(p);
}
```
然后开心地继续写```push_down```，又发现如果下传```pas```标记，那么就无法及时解封，所以干脆不传了。所以```push_down```函数：
```cpp
void push_down(int p)//千万注意顺序和取模。
{
    if(t[p].tag1==0&&t[p].tag2==1) return ;
    if(t[p*2].pas==0)//如果左子节点没被封。
    {
        t[p*2].n1=(t[p*2].n1*t[p].tag2%mod+t[p*2].len*t[p].tag1%mod)%mod;
        t[p*2].tag2=(t[p*2].tag2*t[p].tag2)%mod;
        t[p*2].tag1=(t[p*2].tag1*t[p].tag2+t[p].tag1%mod)%mod;
    }
    if(t[p*2+1].pas==0)//如果右子节点没被封。
    {
        t[p*2+1].n1=(t[p*2+1].n1*t[p].tag2%mod+t[p*2+1].len*t[p].tag1%mod)%mod;
        t[p*2+1].tag2=(t[p*2+1].tag2*t[p].tag2)%mod;
        t[p*2+1].tag1=(t[p*2+1].tag1*t[p].tag2+t[p].tag1%mod)%mod;
    }
    t[p].tag1=0;t[p].tag2=1;
}
```
那么继续往下，发现如果多次封到同一个地方，那么一次全部解封就会出大问题。这样，我们使```pas```数组意义改变。其代表**这个节点被封的次数。**  
那么封锁代码：
```cpp
void pas(int p,int l,int r)
{
    if(l<=t[p].l&&r>=t[p].r)
    {
        if(t[p].l!=t[p].r) push_down(p);
        t[p].pas++;//封锁次数加1.
        if(t[p].pas==1)//如果这是第一次被封，那么就要处理一遍，把没封的信息更新成封锁后的信息。
        {
            t[p].len=0;
            t[p].n2=(t[p].n2+t[p].n1)%mod;//整个区间全被封了，所以封锁区域的和直接加未封锁区域的和。
            t[p].n1=0;//没有未封锁区域了。
        }
        return ;
    }
    push_down(p);
    int mid=t[p].l+t[p].r>>1;
    if(l<=mid) pas(p*2,l,r);
    if(r>mid) pas(p*2+1,l,r);
    push_up(p);//别忘了更新当前节点信息！
}
```
有封锁，就有解封，反操作一遍即可，代码如下：
```cpp
void dispas(int p,int l,int r)
{
    if(l<=t[p].l&&r>=t[p].r)
    {
        t[p].pas--;//封锁次数减1，也就是减去一层封锁。
        if(t[p].pas==0)
        {
            if(t[p].l==t[p].r) swap(t[p].n1,t[p].n2),t[p].len=1;//压一下行，这时t[p].n1是0，只需换回来即可。
            else push_up(p);//非叶子节点，直接从子节点传上来信息。
        }
        return ;
    }
    push_down(p);
    int mid=t[p].l+t[p].r>>1;
    if(l<=mid) dispas(p*2,l,r);
    if(r>mid) dispas(p*2+1,l,r);
    push_up(p);//别忘了更新！
}
```
然后就是```ask```函数，这时遇到一个问题：如果父节点被封了子节点显然无法知道，怎么办？  
我们可以梳理一下整个逻辑，在父节点被封时，子节点就不会收到封锁后从父节点传下来的信息，封锁后的信息不会乱。  
那么原来子节点就有的懒标记呢？这些标记显然是封锁前的操作留下来的，直接下传即可。所以，我们可以直接查子节点。```ask```函数代码如下：
```cpp
int ask(int p,int l,int r)
{
    if(l<=t[p].l&&r>=t[p].r) return (t[p].n1+t[p].n2)%mod;//查信息时，若此节点被封，n1为0，否则n2为0，所以这里直接这么写可以省去两个if判断。
    push_down(p);
    int mid=t[p].l+t[p].r>>1,ans=0;
    if(l<=mid) ans=(ans+ask(p*2,l,r))%mod;
    if(r>mid) ans=(ans+ask(p*2+1,l,r))%mod;
    return ans%mod;
}
```
完整代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int MAXN=2e5+10,mod=1e9+7;
struct pasx//封锁信息结构体。
{
    int l,r;
    pasx(int l_=0,int r_=0):l(l_),r(r_){}
};
vector<pasx> jie[MAXN];//每一次操作后需要解封的区间存储。
struct node
{
    int l,r,pas,n1,n2,tag1,tag2,len;
}t[MAXN<<2];
int n,m,a[MAXN];
void push_up(int p)
{
    if(t[p].pas>0) return ;
    t[p].n1=(t[p*2].n1+t[p*2+1].n1)%mod;
    t[p].n2=(t[p*2].n2+t[p*2+1].n2)%mod;
    t[p].len=t[p*2].len+t[p*2+1].len;
}
void build(int p,int l,int r)
{
    t[p].l=l;t[p].r=r;t[p].tag1=0;t[p].tag2=1;t[p].pas=0;t[p].n2=0;
    if(l==r)
    {
        t[p].n1=a[l];
        t[p].len=1;
        return ;
    }
    int mid=l+r>>1;
    build(p*2,l,mid);build(p*2+1,mid+1,r);
    push_up(p);
}
void push_down(int p)
{
    if(t[p].tag1==0&&t[p].tag2==1) return ;
    if(t[p*2].pas==0)
    {
        t[p*2].n1=(t[p*2].n1*t[p].tag2%mod+t[p*2].len*t[p].tag1%mod)%mod;
        t[p*2].tag2=(t[p*2].tag2*t[p].tag2)%mod;
        t[p*2].tag1=(t[p*2].tag1*t[p].tag2+t[p].tag1%mod)%mod;
    }
    if(t[p*2+1].pas==0)
    {
        t[p*2+1].n1=(t[p*2+1].n1*t[p].tag2%mod+t[p*2+1].len*t[p].tag1%mod)%mod;
        t[p*2+1].tag2=(t[p*2+1].tag2*t[p].tag2)%mod;
        t[p*2+1].tag1=(t[p*2+1].tag1*t[p].tag2+t[p].tag1%mod)%mod;
    }
    t[p].tag1=0;t[p].tag2=1;
}
void change1(int p,int l,int r,int c)
{
    if(t[p].pas>0) return ;
    if(l<=t[p].l&&r>=t[p].r)
    {
        t[p].tag1=(t[p].tag1+c)%mod;
        t[p].n1=(t[p].n1+c*t[p].len%mod)%mod;
        return ;
    }
    push_down(p);
    int mid=t[p].l+t[p].r>>1;
    if(l<=mid) change1(p*2,l,r,c);
    if(r>mid) change1(p*2+1,l,r,c);
    push_up(p);
}
void change2(int p,int l,int r,int c)
{
    if(t[p].pas>0) return ;
    if(l<=t[p].l&&r>=t[p].r)
    {
        t[p].tag2=t[p].tag2*c%mod;
        t[p].n1=t[p].n1*c%mod;
        t[p].tag1=t[p].tag1*c%mod;
        return ;
    }
    push_down(p);
    int mid=t[p].l+t[p].r>>1;
    if(l<=mid) change2(p*2,l,r,c);
    if(r>mid) change2(p*2+1,l,r,c);
    push_up(p);
}
void pas(int p,int l,int r)
{
    if(l<=t[p].l&&r>=t[p].r)
    {
        if(t[p].l!=t[p].r) push_down(p);
        t[p].pas++;
        if(t[p].pas==1)
        {
            t[p].len=0;
            t[p].n2=(t[p].n2+t[p].n1)%mod;
            t[p].n1=0;
        }
        return ;
    }
    push_down(p);
    int mid=t[p].l+t[p].r>>1;
    if(l<=mid) pas(p*2,l,r);
    if(r>mid) pas(p*2+1,l,r);
    push_up(p);
}
void dispas(int p,int l,int r)
{
    if(l<=t[p].l&&r>=t[p].r)
    {
        t[p].pas--;
        if(t[p].pas==0)
        {
            if(t[p].l==t[p].r) swap(t[p].n1,t[p].n2),t[p].len=1;
            else push_up(p);
        }
        return ;
    }
    push_down(p);
    int mid=t[p].l+t[p].r>>1;
    if(l<=mid) dispas(p*2,l,r);
    if(r>mid) dispas(p*2+1,l,r);
    push_up(p);
}
int ask(int p,int l,int r)
{
    if(l<=t[p].l&&r>=t[p].r) return (t[p].n1+t[p].n2)%mod;
    push_down(p);
    int mid=t[p].l+t[p].r>>1,ans=0;
    if(l<=mid) ans=(ans+ask(p*2,l,r))%mod;
    if(r>mid) ans=(ans+ask(p*2+1,l,r))%mod;
    return ans%mod;
}
signed main(  )
{
    cin>>n>>m;
    for(int i=1;i<=n;i++) scanf("%d",&a[i]);
    build(1,1,n);
    for(int i=1;i<=m;i++)
    {
        int op,l,r,x;
        scanf("%d%d%d",&op,&l,&r);
        if(op<=3) scanf("%d",&x);
        if(op==1) change1(1,l,r,x);
        else if(op==2) change2(1,l,r,x);
        else if(op==3)
        {
            jie[i+x].push_back(pasx(l,r));
            pas(1,l,r);
        }
        else cout<<ask(1,l,r)<<'\n';
        for(auto &j:jie[i]) dispas(1,j.l,j.r);
    }
    return 0;
}
```
感谢观看，如有错误请指出。
