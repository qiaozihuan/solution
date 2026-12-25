因为在看 A，B 时脑子比较迟钝，看这个题时脑子比较清醒，所以这个题个人感觉难度不太大。

由于这这场 A，B 都是神秘题目，大胆猜测这个题也很神秘。

手玩一下，如果 $n=3$，那么 $m=2$ 可以构造直角三角形，$m=3$ 可以构造锐角三角形。

如果 $n=4$，发现 $m\le 3$ 是可以构造的，$n=5$ 时也是如此。

大胆猜测 $n\ge 4$ 时 $m\ge 4$ 无解。这个是对的，原因是凸 $n$ 边形的内角和是 $(n-2)\pi$，如果 $m\ge 4$，则内角和一定小于 $(n-4)\pi+4\times \dfrac{\pi}{2}=(n-2)\pi$，与上文矛盾。

接下来只需要做 $m\le 3$ 了，先思考 $m=0$，我们发现这相当于构造凸包。

直接做太麻烦了，考虑构造一个上凸壳，并且只保留斜率为正的线段。

我们需要 $O(n)$ 种不同斜率的线段，同时，线段长度还不能太长。所以，我们需要钦定线段在 x 轴和 y 轴的跨度不超过 $lim$。

对于 $lim$ 有一个约束 $n\times lim\le V$，所以我们可以让 $lim=1000$，这样可以产生的不同斜率的线段多于 $n$ 条。

由此，我们从这些线段中选出一些，按照斜率排序就可以构成一个凸壳。对于原题，我们可以在此基础上构造。

以下是我的方法：

首先，我们要求选择的线段在斜率不变的基础上尽可能短。同时，为了方便后面的构造，我们需要使能覆盖凸壳的极小矩形尽可能接近正方形。

所以，我们选线段时可以先选斜率为 $1$ 的线段，然后按斜率大小从中间往两边选。

下设我们构造的凸壳边数为 $c$，起始点是 $(1,0)$，结束点是 $(x,y)$。

如果 $m=0$，让 $c=m-4$，并加入三个点 $(0,0),(x+1,y),(x+1,0)$。

如果 $m=1$，让 $c=m-3$，并加入两个点 $(0,0),(x+1,0)$。

如果 $m=2$，让 $c=m-2$，并加入点 $(x,1)$。

如果 $m=3$，让 $c=m-2$ 并加入点 $(x+1,0)$。（这部分正确性可以结合上文或代码理解）

对于 $lim$ 而言，我们实际上可以分析出 $lim$ 的值是 $O(\sqrt n)$ 级别的。

:::info[代码]{open}

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define mk make_pair
#define ll long long
using namespace std;
const int N=210;
int n,m;
const int limit=1000;
vector<pii> seg;
void init(){
    for(int i=1;i<=limit;i++){
        for(int j=1;j<=i;j++){
            if(__gcd(i,j)==1){
                seg.emplace_back(i,j);
            }
        }
    }
    sort(seg.begin(),seg.end(),[&](pii a,pii b){
        return a.se*b.fi>b.se*a.fi;
    });
}

void slv(){
    cin>>n>>m;
    if(n==3){
        if(m==0||m==1){
            cout<<"scare\n";
        }else if(m==2){
            cout<<"0 1\n";
            cout<<"0 0\n";
            cout<<"1 0\n";
        }else{
            cout<<"1 2\n";
            cout<<"0 0\n";
            cout<<"2 0\n";
        }
    }else{
        if(m>3){
            cout<<"scare\n";
        }else{
            vector<pii> pgn;
            int x=0,y=1;pgn.emplace_back(x,y);
            int cnt=n;
            if(m==0) cnt-=3;if(m==1) cnt-=2;
            if(m==2) cnt--;if(m==3) cnt--;
            vector<pii> now,tmp;
            for(auto ed:seg){
                if(now.size()+tmp.size()>=cnt-1) break;
                now.emplace_back(ed.se,ed.fi);
                if(ed.fi!=ed.se) tmp.emplace_back(ed.fi,ed.se);
            }reverse(now.begin(),now.end());
            for(auto ed:tmp) now.push_back(ed);
            for(int i=2;i<=cnt;i++){
                x+=now[i-2].fi,y+=now[i-2].se;
                pgn.emplace_back(x,y);
            }
            if(m==0){
                pgn.emplace_back(x+1,y);
                pgn.emplace_back(x+1,0);
                pgn.emplace_back(0,0);
            }else if(m==1){
                pgn.emplace_back(x,0);
                pgn.emplace_back(0,0);
            }else if(m==2){
                pgn.emplace_back(x,1);
            }else{
                pgn.emplace_back(x+1,0);
            }
            reverse(pgn.begin(),pgn.end());
            for(auto ed:pgn){
                cout<<ed.fi<<' '<<ed.se<<'\n';
            }
        }
    }
}
int main(){
    //freopen("1.in","r",stdin);
    //freopen("1.out","w",stdout);
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int t=1;cin>>t;init();
    while(t--) slv();cerr<<clock()*1.0/CLOCKS_PER_SEC<<endl;
    return 0;
}
```

:::
