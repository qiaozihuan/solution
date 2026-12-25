UPD：被题解爆破帖爆了，代码有个符号写错了。但是这个 case 好像不会用到？

一个比较不需要带脑子的做法？

题目可以翻译为：
- 给你 $m=2n$ 个数 $a_1\sim a_m$，以及 $b_0=1$。
- 给出 $n$ 个独立的限制 $(x,y)$（即每个人的限制），表示 $a_x$ 要排在 $a_y$ 前面。
- 排列这 $m$ 个数为 $b_1\sim b_m$，使 $\sum_{i=1}^{m} |b_{i-1}-b_i|$ 最大。

如果没有限制这是一个经典问题。$|x|=\max\{x,-x\}$，于是每个绝对值相当于给相邻两个**位置**分别分配一个 $-1$ 和 $1$ 的系数。可以证明答案是峰谷交错的，于是确定了每个位置的系数，优先把大的**数**分给系数大的**位置**即可。

由于所有数都大于 $1$，所以只需要考虑给 $b_0$ 分配 $-1$，给 $b_1$ 分配 $1$ 的情况。下文也只考虑这种情况。

---

考虑加入限制怎么做。先不考虑末尾的数，那么每个位置的系数就只能是 $-2,0,2$。思考确定每个**数**的系数后怎么确定是否合法。

首先系数为 $0$ 的数可以放在任何位置，直接不管它。那么排列后系数一定是 $+2,-2$ 交替的，由上文我们只考虑 $+2$ 在前的情况。容易发现唯一不合法的情况是，所有 $+2$ 系数的**数**都被要求排列在 $-2$ 系数的**数**后面。

---

现在来考虑末尾的数，与题解区其他做法不同，我们直接枚举末尾是哪个数。

首先这个数能被排在末尾肯定不能被要求排在另一个数前面。然后这个数就和其他数没关系了。把其他 $m-1$ 个数抽出来，设为 $c_1\sim c_{m-1}$。

分讨两种情况：

末尾的系数是 $-1$ 时，$c$ 中系数为 $2$ 的**数**会比系数为 $-2$ 的**数**多一个，所以一定是合法的。贪心地让前 $n-1$ 个数系数为 $-2$，后 $n$ 个数的系数为 $2$ 即可。

末尾的系数是 $1$ 时，$c$ 中系数为 $2$ 的**数**和系数为 $-2$ 的**数**一样多。理想情况是前 $n-1$ 个赋 $-2$，后 $n-1$ 个赋 $2$ 的系数。如果这种情况不合法，调整一下就可以了。具体地，在理想方案的基础上，把第 $n$ 个数的系数和第 $n-1/n+1$ 个数的系数交换即可。很容易证明其最优。

举个例子，枚举末尾后剩下 $m-1=2n-1=7$ 个数。
- 末尾系数是 $-1$ 时赋系数 $\{-2,-2,-2,2,2,2,2\}$。
- 末尾系数是 $1$ 时理想系数 $\{-2,-2,-2,0,2,2,2\}$。
  - 如不合法，调整为 $\{-2,-2,0,-2,2,2,2\}$ 或 $\{-2,-2,-2,2,0,2,2\}$。


然后就做完了，个人认为证明难度是很低的，代码难度也不高。

---

实现的时候，需要求形如“除了 $a_x$ 外的前 $n$ 小/后 $n$ 大”状物，根据 $x\leq n$ 和 $x>n$ 两种情况处理即可。包括判合法的所有信息都可以排序后用前后缀和处理。

时间复杂度 $O(n\log n)$，瓶颈在排序。代码里有注释可供参考。

::::info[完整代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define GP pair<int,int>
#define MP make_pair
using namespace std;int read();
const int N=200005;
int n,m,ps[N],pS[N],b[N],B[N],res;
GP e[N];int blmax[N],brmin[N];
signed main(){
	//ios::sync_with_stdio(false);
	//cin.tie(0);cout.tie(0);
    int T=read();while(T--){
        n=read();m=0;res=0;
        for(int i=1;i<=n;i++){
            int x=read();int y=read();
            e[i]=MP(x,y);
            ps[++m]=x;ps[++m]=y;
        }sort(ps+1,ps+1+m);
        if(n==1){
        	//特判一下 n=1 
            res=(e[1].first-1)+abs(e[1].first-e[1].second);
            printf("%lld\n",res);continue;
        }
        for(int i=1;i<=m;i++) pS[i]=pS[i-1]+ps[i];
        for(int i=1;i<=n;i++){
            b[lower_bound(ps+1,ps+1+m,e[i].first)-ps]=-i;
            b[lower_bound(ps+1,ps+1+m,e[i].second)-ps]=i;
            //给起点赋-i的编号，给终点赋i的编号 方便判断合法 
        }
        blmax[0]=-N;
        for(int i=1;i<=m;i++) blmax[i]=max(blmax[i-1],b[i]);
        brmin[m+1]=N;
        for(int i=m;i>=1;i--) brmin[i]=min(brmin[i+1],b[i]);
        for(int i=1;i<=m;i++) B[i]=B[i-1]+b[i];
        for(int t=1;t<=m;t++){
            if(b[t]<0) continue;
            res=max(res,ps[t]);
            /*
            t = -1
            -2 -2 -2 +2 -1 +2 +2 +2
			t = +1
			-2 -2 -2 0 +2 +2 +1 +2  
			or -2 -2 0 -2 +2 +2 +1 +2 (*1) 
			or -2 -2 -2 +2 0 +2 +1 +2 (*2)
            */
            if(t<=n){
                //t = +1
                if(brmin[m-n+2]>0 && B[m]-B[m-n+1]+B[n]-b[t]==0){
                	//不合法 即后n-1个数都是终点 且 编号和为0 
                    res=max(res,
                        2*((pS[m]-pS[m-n+1])-(pS[n+1]-ps[t]-ps[n-(t==n)]))+ps[t]);//*1
                    res=max(res,
                        2*((pS[m]-pS[m-n]-ps[n+2])-(pS[n]-ps[t]))+ps[t]);//*2
                }else{
                	//合法 
                    res=max(res,
                        2*((pS[m]-pS[m-n+1])-(pS[n]-ps[t]))+ps[t]);
                }
                //t = -1
                res=max(res,2*((pS[m]-pS[m-n])-(pS[n]-ps[t]))-ps[t]);
            }else{
                //t = +1
                if(blmax[n-1]<0 && B[m]-B[m-n]-b[t]+B[n-1]==0){
                	//不合法 即前n-1个数都是起点 且 编号和为0 
                    res=max(res,
                        2*(-(pS[n-1])+(pS[m]-pS[m-n-1]-ps[t]-ps[n+1+(t==n+1)]))+ps[t]);//*2
                    res=max(res,
                        2*(-(pS[n]-ps[n-1])+(pS[m]-pS[m-n]-ps[t]))+ps[t]);//*1
                }else{
                	//合法 
                    res=max(res,
                        2*(-(pS[n-1])+(pS[m]-pS[m-n]-ps[t]))+ps[t]);
                }
                //t = -1
                res=max(res,2*((pS[m]-pS[m-n-1]-ps[t])-(pS[n-1]))-ps[t]);
            }
        }printf("%lld\n",res-1);//出发点是1而不是0 
    }
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```

::::
