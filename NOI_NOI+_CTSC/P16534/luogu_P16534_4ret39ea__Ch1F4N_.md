不妨归纳地构造，我们尝试按照从前往后的顺序将每个位置调整为最终状态的值。

不妨假设当前我们需要把位置 $1$ 的值变成最终状态的值，我们希望知道其他位置的值移动到第一个位置大概会变成多少，如果不考虑先往前移再往后移的话，显然位置 $i$ 的值移动到位置 $1$ 会变成 $a_i+i-1$。

**一个关键想法：既然我们关心这个变量，那么不妨直接考虑这个变量构成的序列**。也就是令 $b_i=a_i+i-1$，那么如果每次只是选一个数移动到开头的话，就是找一个 $b_i$ 移动到开头，然后删掉开头的数，这对其他的 $b_j$ 的影响形如：若 $j<i$ 则 $b_j$ 不变，否则 $b_j$ 减 $1$。

注意到我们要求每次放到开头的 $b_i$ 严格递增，所以不妨找到最靠后的最小 $b_i$ 移动到开头，这样可以直接保证删掉开头后剩下的所有 $b$ 都不小于开头，但是我们需要调整为严格大于开头才合法，怎么办呢。

**考虑构造一些基础操作**。比如说我们连续操作两次位置 $p$ 可以让 $b_p,b_{p+1}$ 都增加 $1$，那么我们在删去开头后对剩下的部分相邻两两配对执行这个操作，如果有没配对的位置对其执行一次题目给出的原本的操作即可。

但是这个办法会在剩下的部分长度为 $1$ 时失效。**再考虑一个关键想法，我们不递归到最小的情况，在更大一点的情况打止**。因为当剩下的部分长度比较长时我们可以将 $b$ 之间的差调的比较开来避免前面的情况发生，具体而言写个搜索发现当 $n \geq 4$ 时总有不超过 $n^2-n$ 次的解，所以递归到 $n \leq 4$ 就直接搜索即可。容易发现总共的次数也不会超过 $n^2-n$。

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int> opt;
bool dfs(vector<int> h,int st){
    if(st>(int)h.size()*(int)h.size()-(int)h.size()) return false;
    bool flag=true;
    for(int i=0;i+1<(int)h.size();i++){
        if(h[i]>=h[i+1]) flag=false;
    }
    if(flag==true) return true;
    for(int i=0;i+1<(int)h.size();i++){
        swap(h[i],h[i+1]);
        h[i]++;
        opt.push_back(i);
        if(dfs(h,st+1)==true) return true;
        opt.pop_back();
        h[i]--;
        swap(h[i],h[i+1]);
    }
    return false;
}
const int maxn = 514+114;
vector<int> ans;
int n;
int a[maxn];
void solve(int now){
    if(n-now+1<=4){
        opt.clear();
        vector<int> h;
        for(int i=now;i<=n;i++) h.push_back(a[i]);
        if(dfs(h,0)==false){
            cout<<"-1\n";
            return ;
        }
        for(int x:opt){
            ans.push_back(x+now);
        }
        cout<<ans.size()<<"\n";
        for(int x:ans) cout<<x<<" ";
        cout<<"\n";
        return ;
    }
    //找到 a[i]+i 最靠后的最小值
    int ch=-1;
    for(int i=now;i<=n;i++){
        if(ch==-1||a[i]+i<=a[ch]+ch) ch=i;
    }
    //把 ch 移动到 now 上
    while(ch>now){
        ans.push_back(ch-1);
        swap(a[ch-1],a[ch]);
        a[ch-1]++;
        ch--;
    }
    //把后面的整体 +1
    for(int i=n;i>ch;i-=2){
        if(i-1>ch){
            ans.push_back(i-1);
            ans.push_back(i-1);
            a[i-1]++;
            a[i]++;
        }else{
            ans.push_back(i);
            swap(a[i],a[i+1]);
            a[i]++;
        }
    }
    solve(now+1);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int t;
    cin>>t;
    while(t--){
        cin>>n;
        ans.clear();
        for(int i=1;i<=n;i++) cin>>a[i];
        solve(1);
    }
    return 0;
}
```
