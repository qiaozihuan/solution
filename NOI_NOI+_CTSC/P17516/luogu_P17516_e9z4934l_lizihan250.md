在一个平面上构造 $n$ 个点，使得至少 $\lfloor \frac{1}{2} n \log_2 n - n \rfloor$ 个点对的距离为 $1$。

这是我近期竞选的不知道第多少个最搞笑题解，而且一个比一个搞笑。

首先一个很朴素的想法是进行类似尺规作图的构造，也就是每次加点时选择当前所有圆产生的交点中的某一个，画一个半径为 $1$ 的圆。很显然，这样是过不了的。容易发现这样构造，每个点周围最多有 $6$ 个与其距离为 $1$ 的点，这是远远不够 $O(\log n)$ 级别的。

但是我们真的要 $O(\log n)$ 级别吗？其实不用。注意到 $\frac{1}{2}\log_2n - 1$ 在 $n \le 5000$ 时是一个小的可怜的数，只有 $5$ 出头一点。那么，如果我们能通过某种构造使得每个点有 $12$ 个距离其为 $1$ 的点，就能通过这道题。

注意到题目本身是在一个分度值为 $10^{-13}$ 的网格上进行的。因此，我们可以把问题想象成在网格上找到一个合适的距离 $d$，使得每个格点距离它为 $d$ 的点数至少为 $12$，然后再进行缩放使得 $d$ 变为 $1$ 即可。一个简单的构造是取 $d = 5 \times 10^{-13}$，此时 $0^2 + 5^2$ 的点对有四种，$3^2 + 4^2 = 5^2$ 的点对有八种，加起来正好是十二种。因此，我们构造一个尽量靠近正方形的点阵，使得上下左右相邻点的距离是 $\frac{1}{d}$ 即可。

然而，注意到斜向点对的启动还是太慢了，所以这样还是无法通过本题。

但是没有关系！我们注意到刚刚的构造（在我的实现下）在 $64 \le n \le 5000$ 时可以通过，而最开始的构造在 $1 \le n \le 168$ 时可以通过，所以只要把两个做法拼一下就过了。

::::success[参考实现]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int Maxn=5000,dx[6]={1,0,-1,-1,0,1},dy[6]={0,1,1,0,-1,-1};
const long long mul=10000000000000;
int T,n,cnt=1;
struct node
{
    int x,y;
    bool operator < (const node &a) const{return x==a.x?y<a.y:x<a.x;}
}nums[Maxn+20];
set<node> st;
queue<node> q;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    nums[1]={0,0};
    st.insert({0,0});
    q.push(nums[1]);
    while(cnt<Maxn)
    {
        node u=q.front();
        q.pop();
        for(int i=0;i<6;i++)
        {
            int nx=u.x+dx[i],ny=u.y+dy[i];
            if(st.find({nx,ny})!=st.end()) continue;
            cnt++,nums[cnt]={nx,ny};
            if(i==0||i==1) q.push({nx,ny});
            st.insert({nx,ny});
        }
    }
    cin>>T;
    while(T--)
    {
        cin>>n;
        if(n<=90)
        {
            for(int i=1;i<=n;i++)
            {
                long long nx=(nums[i].x*2+nums[i].y)*mul/2,ny=(long long)(floor(nums[i].y*mul/2*sqrt(3)));
                cout<<nx<<" "<<ny<<"\n";
            }
        }
        else
        {
            for(int i=1,x=1,y=1,d=1;i<=n;i++)
            {
                cout<<x*mul/5<<" "<<y*mul/5<<"\n";
                if(y<d) y++;
                else if(x>1) x--;
                else d++,x=d,y=1;
            }
        }
    }
    return 0;
}
```
::::
