前言，这篇题解并非正解，而是我和 [Fire\_flys](https://www.luogu.com.cn/user/803348) 发现的[人类智慧](https://www.luogu.com.cn/problem/P7883)做法！

# 题意

题意清晰，不再赘述。

# 解法

首先，这题时间给的非常充裕，我们可以考虑充分发扬人类智慧，按 $x$ 坐标排序。

根据数学直觉，答案中的两个点在数组中肯定不会离得太远，不然曼哈顿距离一定不会特别优，所以我们只取每个点向后的若干个点来计算答案。

在不断努力的卡常与参数调试下，可以发现往后取九百个点算，并且加上一点点卡常小技巧，就可以通过此题！

详见代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define in insert
const int N=4e5+10;
namespace IO{
    const int Size=1<<21;
    char ibuf[Size],obuf[Size],*p1=ibuf,*p2=ibuf,*p3=obuf;
    #ifdef ONLINE_JUDGE
    #define getchar() (p1==p2&&(p2=(p1=ibuf)+fread(ibuf,1,Size,stdin),p1==p2)?EOF:*p1++)
    #define putchar(x) (p3-obuf<Size?*p3++=(x):(fwrite(obuf,1,Size,stdout),p3=obuf,*p3++=(x)))
    #endif
    inline void flush(){fwrite(obuf,1,p3-obuf,stdout);p3=obuf;}
    template<class T>
    inline void read(T &x){
        x=0;bool f=0;char ch=getchar();
        while(!isdigit(ch)) f|=(ch=='-'),ch=getchar();
        while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
        x=f?-x:x;
    }
    template<class T>
    inline void write(T x){
        if(x<0)putchar('-'),x=-x;
        if(x>9)write(x/10);
        putchar(x%10+48);
    }
}using namespace IO;
struct node{
    int x,y;
    inline bool operator<(const node &t)const{return x<t.x;}
}p[N];
signed main(){
    int n,k;read(n);read(k);
    vector<int>ans;multiset<int>q;
    F(i,1,n)read(p[i].x),read(p[i].y);
    sort(p+1,p+n+1);
    F(i,1,n){
        int lim=min(n,i+900);
        F(j,i+1,lim){
            int dis=abs(p[i].x-p[j].x)+abs(p[i].y-p[j].y);
            if(q.size()<k)q.in(dis);
            else if(dis<*q.rbegin()){
                q.in(dis);
                if(q.size()>k)q.erase(prev(q.end()));
            }
        }
    }
    ans.reserve(q.size());
    for(auto&x:q)ans.push_back(x);
    sort(begin(ans),end(ans));
    for(auto&x:ans)write(x),putchar('\n');
    flush();return 0;
}
```
