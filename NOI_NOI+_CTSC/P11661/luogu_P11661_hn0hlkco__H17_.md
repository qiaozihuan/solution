## 前言

本题卡空间、卡时间，请谨慎考虑是否作答。

## 题目分析

和区间最值有关系，而且放在取模里完全没办法规避掉，所以建一个笛卡尔树。

由于有取模，考虑经典根号分治：
1. 如果 $a$ 很小，那就需要求 $[l,r]$ 内对 $x$ 取模为 $y$ 的数的数量；
2. 否则，需要求 $[l,r]$ 内 $x$ 的个数。

考虑这两个问题的时间复杂度（假设根号分治的阈值是 $B$）：
1. 考虑离线之后暴力维护 $O(nB+q)\to O(nB+n\log n)$；
2. 考虑离线之后直接用数组维护，复杂度 $O(n+q)\to O(\frac{n^2}{B}\log n)$。

理论取 $B=\sqrt{n\log n}$ 最优，可以做到 $O(n\sqrt{n\log n}+n\log n)$。

然后通过未知方法 ad-hoc 了一个算法：直接暴力把一边的数扔进桶里，另一边查询。这个算法单次是 $O(len)$ 的。你在笛卡尔树里做上面那个根号分治之前先判断跑这个算法是不是更优。

这里时间复杂度我不会证明，但是其他题解证明比较充分，可以取其他题解学习。这里直接给结论，时间复杂度 $O(n\sqrt n)$。

需要进行调 $B$ 以及两种算法之间的比较参数来卡常。空间应该也不够用，原因是离线下来需要存的东西太多了，所以第二种维护出现数组直接树上启发式合并，在线做不需要存下来。

## 代码实现

用 C++23 交的，我希望它不会因为评测机波动 TLE 掉。

```cpp
#include<bits/stdc++.h>
#define getchar getchar_unlocked
#define putchar putchar_unlocked
using namespace std;
constexpr int N=5e5+1,B=1024,C=17;
void read(int&x){
    char ch=getchar();
    while(isdigit(ch))
        x=(x<<3)+(x<<1)+(ch&15),ch=getchar();
    return;
}
void write(long long x){
    if(x>=10)
        write(x/10);
    putchar((x%10)^48);
    return;
}
int n,rt,a[N],b[N],buc[N],cur[N],cnt[B];
long long ans;
vector<array<int,3> >vec[N];
array<int,2>tr[N];
void build(){
    stack<int>st;
    for(int i=1;i<=n;i++){
        while(!st.empty()&&a[st.top()]<=a[i])
            tr[i][0]=st.top(),st.pop();
        if(st.empty())
            rt=i;
        else
            tr[st.top()][1]=i;
        st.push(i);
    }
    return;
}
void calc(int l,int r,int x,int y){
    vec[x].push_back({r,y,1});
    if(l!=1)
        vec[x].push_back({l-1,y,-1});
    return;
}
void dfs(int l,int r,int u){
    if(!tr[u][0]&&!tr[u][1]){
        cur[b[u]]++,ans++;
        return;
    }
    if((u<<1)<l+r){
        if(tr[u][0]){
            dfs(l,u-1,tr[u][0]);
            for(int i=l;i<u;i++)
                cur[b[i]]--;
        }
        dfs(u+1,r,tr[u][1]);
    }
    else{
        if(tr[u][1]){
            dfs(u+1,r,tr[u][1]);
            for(int i=r;i>u;i--)
                cur[b[i]]--;
        }
        dfs(l,u-1,tr[u][0]);
    }
    cur[b[u]]++;
    if((r-l)*C<min(u-l,r-u)*B){
        if((u<<1)<l+r){
            for(int i=l;i<=u;i++)
                buc[b[i]%a[u]]++;
            for(int i=u;i<=r;i++)
                ans+=buc[b[i]%a[u]];
            for(int i=l;i<=u;i++)
                buc[b[i]%a[u]]--;
        }
        else{
            for(int i=u;i<=r;i++)
                buc[b[i]%a[u]]++;
            for(int i=l;i<=u;i++)
                ans+=buc[b[i]%a[u]];
            for(int i=u;i<=r;i++)
                buc[b[i]%a[u]]--;
        }
        if((u<<1)<l+r){
            for(int i=l;i<u;i++)
                cur[b[i]]++;
        }
        else{
            for(int i=r;i>u;i--)
                cur[b[i]]++;
        }
        return;
    }
    if(a[u]<B){
        if((u<<1)<l+r){
            for(int i=l;i<=u;i++)
                calc(u,r,a[u],b[i]%a[u]);
        }
        else{
            for(int i=u;i<=r;i++)
                calc(l,u,a[u],b[i]%a[u]);
        }
    }
    else{
        if((u<<1)<l+r){
            for(int i=l;i<=u;i++)
                for(int j=b[i]%a[u];j<N;j+=a[u])
                    ans+=cur[j];
        }
        else{
            for(int i=u;i<=r;i++)
                for(int j=b[i]%a[u];j<N;j+=a[u])
                    ans+=cur[j];
        }
    }
    if((u<<1)<l+r){
        for(int i=l;i<u;i++)
            cur[b[i]]++;
    }
    else{
        for(int i=r;i>u;i--)
            cur[b[i]]++;
    }
    return;
}
string program(){
    read(n);
    getchar();
    for(int i=1;i<=n;i++)
        read(a[i]);
    getchar(),getchar();
    for(int i=1;i<=n;i++)
        read(b[i]);
    build(),dfs(1,n,rt);
    for(int i=1;i<B;i++)
        sort(vec[i].begin(),vec[i].end(),[](const array<int,3>&a,const array<int,3>&b)->bool{
            return a[0]<b[0];
        });
    for(unsigned i=1;i<B;i++){
        memset(cnt,0,sizeof(cnt));
        for(int j=1,k=0;j<=n&&k<vec[i].size();j++){
            cnt[b[j]%i]++;
            while(k<vec[i].size()&&vec[i][k][0]==j)
                ans+=vec[i][k][2]*cnt[vec[i][k][1]],k++;
        }
    }
    write(ans);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
