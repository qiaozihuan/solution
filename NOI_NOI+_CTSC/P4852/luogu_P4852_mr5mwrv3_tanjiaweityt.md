MLE:Memory Limit Enough  
有点诡异的一道 dp，本题解包含:
- 维护了 $n$ 个单调队列
- 莫名使用栈来存储方案

##
观察题目数据就不难发现，只要知道连抽的方案则整个方案就是确定的。而又因为我们要输出方案，故直接设状态 $f_{i,j}$ 表示到了第 $i$ 张牌后，总共用了 $j$ 次连抽，且 **$i$ 不一定是最后一次连抽**的最大欧气值。  
既然我们设的状态和连抽次数有关系，故直接从连抽次数下手来转移：
$$f_{i,j} = \max(f_{k-1,j-1}+a_k+\sum_{t=k+c}^{i}a_i)$$
$k$ 是最后一次连抽的开头，则 $k\in[i-c-d+1,i-c+1]$。  
求和部分化为前缀和 $s_i-s_{k+c-1}$，将 $s_i$ 提出 max，变为一个只和 $k$ 有关的表达式：  
$$f_{i,j} = s_i+\max(f_{k-1,j-1}+a_k-s_{k+c-1})$$
到这里就很明显了，$k$ 在一个窗口内移动，故直接用单调队列维护。但是由于还有第二个维度 $j$，所以我开了 $n$ 个单调队列，对于每一个 $j$ 都维护一遍最大值，最后答案就是 $f_{cnt,n}$（$cnt$ 是卡牌总数）
## 
这里我用了个唐诗方法来记录方案。在转移的时候记录其来源，最后倒着输出答案即可。  
- 代码里为了方便把所有的 $k$ 都改成了 $k+1$。
::::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
#define sq(x) f[(x)][j]+a[(x)+1]-s[(x)+c]

const int N = 2e5+5;
const int INF = 0x3f3f3f3f;
int n,m,c,d,cnt;
int a[N],s[N];
int f[200001][41],g[200001][41];
deque<int> q[50];

signed main(){
    cin>>n>>m>>c>>d;
    cnt = c*n+m;
    for(int i=1;i<=cnt;i++){
        cin>>a[i];
        s[i] = a[i]+s[i-1];
    }
    // q[0].push_back(0);
    memset(f,-0x3f,sizeof(f));
    for(int i=0;i<=d;i++){
        f[i][0] = s[i];
    }
    for(int i=1;i<=cnt;i++){
        if(i-c >= 0){
            for(int j=0;j<=n;j++){
                int k = i-c;
                while(!q[j].empty() && sq(q[j].back()) < sq(k))q[j].pop_back();
                q[j].push_back(k);
                while(!q[j].empty() && q[j].front() < i-c-d)    q[j].pop_front();
            }
        }
        for(int j=1;j<=n;j++){
            if(q[j-1].empty())  continue;
            int k = q[j-1].front();
            f[i][j] = s[i]+f[k][j-1]+a[k+1]-s[k+c];
            g[i][j] = k;
        }
    }
    cout<<f[cnt][n]<<endl;
    int k = g[cnt][n];
    int i = n;
    stack<int> st;
    while(k){
        st.push(k+1);
        k = g[k][i-1];
        i--;
    }
    while(!st.empty()){
        cout<<st.top()<<' ';st.pop();
    }
    return 0;
}
```
::::
