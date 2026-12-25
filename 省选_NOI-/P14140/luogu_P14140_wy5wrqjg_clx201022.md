### 前言
神秘卡常，快读快写最有用的一集。
### 暴力
根据题面容易得出，每次试炼中所有可能成为诺艾儿的攻击目标的魔族 $(i,a_i)$ 在 $l$ 到 $r$ 中满足

$$(\sum_{j=l}^{i-1}[a_j<a_i])<k$$

[注意到可以用树状数组解决，5pts 到手。](https://www.luogu.com.cn/record/238477861)

### 优化
观察数据范围可以发现，询问的次数和 $n$ 最大为一个数量级，因此对每个位置的魔族 $(i,a_i)$ 提前维护数据可以优化时间复杂度。

容易发现当 $l\le i\le r$ 时，$r$ 的大小并不影响 $i$ 对答案的贡献。仅 $l$ 要求在 $l\le j<i$ 中满足 $a_j<a_i$ 的 $j$ 的个数小于 $k$。容易证明，对于一个魔族 $(i,a_i)$，当 $l_1$ 可行时，令 $l_1<l_2\le i$，$l_2$ 也必然可行。因此，对于每个 $i$，我们维护一个最小的 $lmost_i$ 使得 $lmost_i$ 对于 $i$ 可行。

考虑 $lmost_i$ 的求法：因为求最小的左边界，所以任何大于 $lmost_i$ 的边界必然可行，可以二分。
### 代码
```cpp
#include<vector>
#include<cstdio>
#include<algorithm>/*
template<class data=int,data zero=0>*/
class Binary_Index_Tree
{
    using data=int;
    constexpr static data zero=0;
	private:
    std::vector<data>BIT;
    public:
    void reset()
    {
        std::fill(BIT.begin(),BIT.end(),zero);
    }
    int lowbit(const int x)const
    {
        return x&(-x);
    }
    Binary_Index_Tree(int x=0,data y=zero)
    {
        BIT=std::vector<data>(x,y);
    }
    void kuorong(int x)
    {
        if(x<=BIT.size())
            return;
        const auto old_size=BIT.size();
        BIT.resize(x);
        const auto new_size=BIT.size();
        for(int i=old_size;i<new_size;i++)
        {
            BIT[i]=zero;
            BIT[i]+=query(i-1)-query(i-lowbit(i)+1-1);
        }
        return;
    }
    data query(int x)
    {
        kuorong(x+1);
        data wer=zero;
        for(;x>0;x-=lowbit(x))
        {
            wer+=BIT[x];
        }
        return wer;
    }
    void change(int x,const data d)
    {
        kuorong(x+1);
        for(;x!=0&&x<BIT.size();x+=lowbit(x))
        {
            BIT[x]+=d;
        }
    }
};
```
神秘树状数组
```cpp
const int maxn=1000000,maxq=1000000;
Binary_Index_Tree B(maxn+1);
using namespace std;
int n,k,q;
struct qv
{
    int a;
    operator int&(){return a;}
}a[maxn+1];
int pos[maxn+1],lmost[maxn+1];
struct problems
{
    int l,r,id,ans;
}p[maxq+1];
inline void sol_lmost(const int x)
{
    int j=pos[x];//危险度 x 所对应的位置
    int cnt=B.query(j-1);//有多少危险度小的魔族在它前面
    if(cnt<k)lmost[j]=1;//111
    else
    {
        int l=1,r=j,mid;
        while(l<r)//[l,r]
        {
            mid=(l+r)>>1;
            if(cnt-B.query(mid-1)<k) r=mid;
            else l=mid+1;//如果 mid 作为左边界行，那 r 取最小值；不行，那 l 直接 +1
        }
        lmost[j]=r;
    }//cnt>=k
    B.change(j,1);//更新一下
}
```
此处从小到大枚举了每个危险度对应的位置，因为每个魔族对答案的贡献只需考虑比它危险度小的魔族。  
二分则将 $l$、$r$ 作为闭区间考虑。 
```cpp
inline void sol_ans()
{
    B.reset();//废物利用(bushi)
    sort(p+1,p+q+1,[](problems a,problems b){if(a.r==b.r)return a.l<b.l;return a.r<b.r;});
    for(int j=1,mozu=1;j<=q;j++)//处理询问
    {
        for(;mozu<=p[j].r;mozu++)
        {
            B.change(lmost[mozu],1);
            B.change(mozu+1,-1);
            //对于 lmost 到 mozu 产生 1 的贡献
        }//r 单调，mozu只增
        p[j].ans=B.query(p[j].l);
    }
    sort(p+1,p+q+1,[](problems a,problems b){return a.id<b.id;});
}
```
此处已预处理 $l$，将 $r$ 递增排序处理。
必须 $r$ 覆盖到 $lmost_i$ 才可计算贡献。
```cpp
using LL=int;
inline LL read(int read_char()=std::getchar)
{
    LL x=0;
	bool f=0;
    char ch=read_char();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-')
            f^=1;
        ch=read_char();
    }
    while('0'<=ch&&ch<='9')
	{
        x=(x<<1)+(x<<3)+(ch^'0');
	    ch=read_char();
	}
    return x*(f?-1:1);
}
inline void write(LL x,int write_char(int)=std::putchar)
{
    if(x<0)
        write_char('-'),x=-x;
    if(x>9)
        write(x/10);
    write_char((x%10)^'0');
    return;
}
```
爱常数 TV
```cpp
int main()
{
    n=read();
    k=read();
    q=read();
    for(int i=1;i<=n;i++)
    {
        (int&)a[i]=read();
        pos[a[i]]=i;
        //a[i].lmost
        //最左的边界使得其正好有 k-1 个前置魔族
        //再左就不行了
    }
    for(int i=1;i<=n;i++)
        sol_lmost(i);
    for(int i=1;i<=q;i++)
    {
        p[i].l=read();
        p[i].r=read();
        p[i].id=i;
    }
    sol_ans();
    for(int i=1;i<=q;i++)
    {
        write(p[i].ans);
        putchar('\n');
    }
    return 0;
}
```
[实测](https://www.luogu.com.cn/record/240586422)
