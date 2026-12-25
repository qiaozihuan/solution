## 前言

这么有意思的数据结构题居然没人写题解。

## Description

> 平面直角坐标系上有 $n$ 个点，第 $i$ 个点在 $(x_i, y_i)$ 的位置，颜色为 $c_i$。颜色共有 $k$ 种。
>
> 在坐标系上选择一条水平线段，其覆盖范围为这条线段正下方的一个矩形。
>
> 选出这样一条线段，要求其在满足覆盖范围内所有颜色的点不能同时包含的前提下，且覆盖范围内的点数尽可能多。求出其覆盖的点数的最大值。
>
> $2\le c_i\le k\le n\le 2\times 10^5$，$1\le x_i,y_i\le 10^9$。

## Solution

尝试刻画一下线段能覆盖的范围的条件。

考虑钦定一种颜色的点不被覆盖，则我们从这种颜色的点开始，向上延伸无限长，得到的射线就是这条线段不能经过的地方。

由于要求覆盖最多，因此线段在合法范围内取到最长一定是最优的。

![](https://cdn.luogu.com.cn/upload/image_hosting/akphwkpr.png)

如上图，假设钦定灰色点不被覆盖，红色射线为选择的线段不能经过的地方，蓝色线段为选择的线段的可能位置。

直觉告诉我们，所有颜色对应的蓝色线段总数不会很多。因为你发现这是一个线段树状物，从下到上，每个钦定的点出现时都会将其所属的蓝色线段一分为二，即增加两条。

对每个颜色都如此分析，因此蓝色线段的总数是 $O(n)$ 级的。

---

接下来计算就是简单的了，离散化后按 $y$ 排序，维护每种颜色出现的 $x$ 值的集合，加入新点时，先将所有在其下方的点加入数据结构。找到对应颜色的两侧端点，计算其下方的线段答案。

最顶端的答案最后单独计算。

时间复杂度 $O(n\log n)$。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

#ifdef ONLINE_JUDGE
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#endif

// ...

class BinaryIndexTree{
    private:
        int n;
        vector<int> v;

    public:
        BinaryIndexTree(int _n=0):n(_n),v(_n+1,0){}
        void reset(int _n=0){*this=BinaryIndexTree(_n);}

        void modify(int x,int w){while(x<=n) v[x]+=w,x+=(x&-x);}
        int query(int x){
            int res=0;
            while(x) res+=v[x],x-=(x&-x);
            return res;
        }
        int query(int l,int r){return l>r?0:query(r)-query(l-1);}
}bit;

struct discrete{
    vector<int> v;
    void insert(int x){v.push_back(x);}
    void init(){sort(v.begin(),v.end()),v.erase(unique(v.begin(),v.end()),v.end());}
    int getid(int x){return lower_bound(v.begin(),v.end(),x)-v.begin()+1;}
    int getori(int x){return v[x-1];}
    void clear(){v.clear();}
    int size(){return (int)v.size();}
}lx,ly;

int n,m;

struct node{
    int x,y,c;
}a[200010];

set<int> t[200010];

int main(){
    
    int T;read(T);
    while(T--){
        read(n,m);
        for(int i=1;i<=n;i++) read(a[i].x,a[i].y,a[i].c);

        for(int i=1;i<=n;i++) lx.insert(a[i].x),ly.insert(a[i].y);
        lx.init(),ly.init();
        for(int i=1;i<=n;i++) a[i].x=lx.getid(a[i].x),a[i].y=ly.getid(a[i].y);

        sort(a+1,a+1+n,[&](node x,node y){return x.y==y.y?x.x<y.x:x.y<y.y;});
        for(int i=1;i<=m;i++) t[i].insert(0),t[i].insert(lx.size()+1);

        int ans=-1;

        bit.reset(lx.size());
        multiset<int> s;
        for(int i=1;i<=n;s.insert(a[i].x),t[a[i].c].insert(a[i].x),i++){
            if(a[i].y!=a[i-1].y){
                for(int x:s) bit.modify(x,1);
                s.clear();
            }

            if(t[a[i].c].find(a[i].x)!=t[a[i].c].end()) continue;

            auto itr=t[a[i].c].lower_bound(a[i].x);
            auto itl=itr;itl--;

            ans=max(ans,bit.query(*itl+1,*itr-1));
        }

        for(int x:s) bit.modify(x,1);
        s.clear();

        for(int c=1;c<=m;c++){
            int lastpos=0;
            for(int i:t[c]) if(i) ans=max(ans,bit.query(lastpos+1,i-1)),lastpos=i;
        }

        println(ans);
        for(int i=1;i<=m;i++) t[i].clear();
        lx.clear(),ly.clear();
    }
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
