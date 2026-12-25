更新了题解，放上了新的基于单栈模拟队列的做法。

略过一些简单的转换，问题变成对边序列双指针，在前删后加的操作下维护并查集结构。

首先考虑双栈模拟队列是在干啥，我们将目前双指针范围内的区间分为前一半与后一半存在两个栈中，前删后加都可以通过栈操作完成，一个栈被删空了就把另一个栈均匀的分成两半并重构为两个栈的情形，由于需要 $x$ 次操作才能引发大小为 $O(x)$ 的重构所以均摊复杂度是线性的。

但是有的时候不能拼接两个栈的信息，比如本题，考虑修改上述算法。我们尝试只用向栈为加入元素和弹出栈尾元素（撤销）模拟队列过程。

下文用 lowbit 代指二进制下最低的非 $0$ 位。

我们还是假装维护了两个栈，一个被删空了就将另一个均分为两半并重构，根据上面的分析这么做并不影响复杂度。

然后考虑将这两个栈放到一起处理，具体而言初始状态下（刚刚重构完）先把左边栈内的元素倒着放，再把右边栈内的元素正着放，当加入元素时就作为右边栈的元素直接塞到最末尾。

当删除元素时，把由右边栈元素构成的极长后缀整个弹出，并将接下来 $x$ 个左边栈元素弹出，这里 $x$ 是左边栈元素总数的 lowbit，在后面的分析中我们会说明这 $x$ 个元素总是连在一起的。然后我们先加入右边栈元素再加入左边栈元素，最后把栈末尾的左边栈元素弹出即可。

首先为什么 $x$ 个左边栈元素会连在一起，显然在每次操作后会多切割出一个由 $x-1$ 个左边栈元素构成的块，由于 $x-1$ 一定可以写成 $2^k-1$ 的形式并且其余的左边栈元素数目一定满足 lowbit 大于 $x$ 所以在这 $x-1$ 个元素都被弹出前左边栈元素总数的 lowbit 一定是小于等于这 $x-1$ 个元素剩下来的元素数目的。

最后是时间复杂度分析，容易发现移动右边栈元素复杂度不超过 $\log n$，因为每次移动的 $2^k$ 步中的 $k$ 不会重复出现，而将左边栈元素取出再放进去的复杂度不超过 $1$ 到 $n$ 中所有数的 lowbit 之和，两者均是 $O(n \log n)$ 的，在本题中再算上并查集的复杂度，总复杂度 $O(n \log^2 n + q)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 8e5+114;
int sz[maxn],fa[maxn];
int n,m,q;
int found(int u){
    return (fa[u]==u?u:found(fa[u]));
}
int U[maxn],V[maxn];
int key[maxn];
stack< pair<char,int> > st;
int sum;
void ins(int e,char ty){
    int u=found(U[e]),v=found(V[e]);
    if(u!=v){
        if(sz[u]<sz[v]) swap(u,v),swap(U[e],V[e]);
        sz[u]+=sz[v];
        key[e]=v;
        fa[v]=u;
    }
    st.push({ty,e});
}
void chk(){ 
    vector<int> lt,rt;
    while(st.top().first!='L'){
        if(key[st.top().second]!=0){
            int u=found(U[st.top().second]),v=key[st.top().second];
            sz[u]-=sz[v];
            fa[v]=v;
            key[st.top().second]=0;
        }
        rt.push_back(st.top().second),st.pop();
    }
    int x=(sum&(-sum));
    for(int i=1;i<=x;i++){
        if(key[st.top().second]!=0){
            int u=found(U[st.top().second]),v=key[st.top().second];
            sz[u]-=sz[v];
            fa[v]=v;
            key[st.top().second]=0;
        }
        lt.push_back(st.top().second),st.pop();
    }
    reverse(lt.begin(),lt.end());
    reverse(rt.begin(),rt.end());
    for(int now:rt) ins(now,'R');
    for(int now:lt) ins(now,'L');
}
void rebuild(){
    vector<int> vec;
    while(st.size()>0){
        if(key[st.top().second]!=0){
            int u=found(U[st.top().second]),v=key[st.top().second];
            sz[u]-=sz[v];
            fa[v]=v;
            key[st.top().second]=0;
        }
        vec.push_back(st.top().second);
        st.pop();
    }
    reverse(vec.begin(),vec.end());
    vector<int> L,R;
    for(int i=0;i<(vec.size()+1)/2;i++) L.push_back(vec[i]);
    for(int i=(vec.size()+1)/2;i<vec.size();i++) R.push_back(vec[i]);
    sum=L.size();
    reverse(L.begin(),L.end());
    for(int now:L) ins(now,'L');
    for(int now:R) ins(now,'R');
}   
void del(){
    if(sum==0) rebuild();
    chk();
    if(key[st.top().second]!=0){
        int u=found(U[st.top().second]),v=key[st.top().second];
        sz[u]-=sz[v];
        fa[v]=v;
        key[st.top().second]=0;
    }
    st.pop();
    sum--;
}
int ans[maxn];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m>>q;
    for(int i=1;i<=m;i++){
        cin>>U[i]>>V[i];
        U[i+m]=U[i];
        V[i+m]=V[i];
    }
    for(int i=4*m;i>=1;i--){
        U[i]=U[(i-1)/2+1],V[i]=V[(i-1)/2+1];
        if(i&1) U[i]+=n;
        else swap(U[i],V[i]),U[i]+=n;
    }
    for(int i=1;i<=2*n;i++) sz[i]=1,fa[i]=i;
    int l=1,r=1;
    ins(1,'R');
    for(int i=1;i<=4*m;i++){
        if(r<4*m&&found(max(U[r],V[r]))!=found(max(U[r],V[r])-n)){
            do{
                r++;
                if(r>4*m) break;
                ins(r,'R');
            }while(found(max(U[r],V[r]))!=found(max(U[r],V[r])-n));            
        }
        ans[i]=r;
        del();
    }
    while(q--){
        int l,r;
        cin>>l>>r;
        r=2*(r+1)-1;
        cout<<(2*l+2*m-2>=ans[r]?"YES\n":"NO\n");
    }
    return 0;
}
```
