这是一篇乱搞做法，思路来源于[平面最近点对](https://www.luogu.com.cn/problem/P7883)。

注意到这个题的时限是 $10s$，内存又很大，所以我们充分发扬人类智慧，将所有的点按横坐标排序，根据数学直觉，前 $k$ 短的路径的横坐标一定相差不远，所以我们贪心地取前 $2000$ 个点进行计算，然后如果已经有了 $k$ 个就把最大的那个给删掉然后把当前的加进去，最慢的点 $2.7s$。实测最多可以取到 $12000$ 个点。

代码如下:
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=4e5+10;
namespace FastIO{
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
        if(x<0) putchar('-'),x=-x;
        if(x>9) write(x/10);
        putchar(x%10+48);
    }
}
using namespace FastIO;
struct node{
    int x,y;
    inline bool operator<(const node &t)const{
        return x<t.x;
    }
}p[N];
int n,k;
vector<int> ans;
multiset<int> q;
inline int getdis(int i,int j){
    return abs(p[i].x-p[j].x)+abs(p[i].y-p[j].y);
}
signed main(){
    read(n);read(k);
    for(int i=1;i<=n;i++){
        read(p[i].x);
		read(p[i].y);
    }
    sort(p+1,p+n+1);
    for(int i=1;i<=n;i++){
        int limit=min(n,i+2000);
        for(int j=i+1;j<=limit;j++){
            int dis=getdis(i,j);
            if(q.size()<k)q.insert(dis);
            else if(dis<*q.rbegin()){
                q.insert(dis);
                if(q.size()>k){
                    auto it=q.end();it--;
                    q.erase(it);
                }
            }
        }
    }
    ans.reserve(q.size());
    for(auto x:q)ans.push_back(x);
    sort(ans.begin(),ans.end());
    for(auto x:ans){
        write(x);
		putchar('\n');
    }
    flush();
    return 0;
} 
```
