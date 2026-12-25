## 前言

既然是我学习，那就必然优先学习最简单、好用的。站在巨人的肩膀上可以省去许多不必要的麻烦。

参考了[这个东西](https://peehs-moorhsum.blog.uoj.ac/blog/7891)，或者说我看着这个和 OI-wiki 对应界面学的。

## 题目分析

推出来冲突的概率并不容易，但是其实只要记住怎么哈希就可以一直用。

首先考虑有根树，每个树都要从子树继承一部分。但好像如果出现哈希值是 $0$，就会爆掉，所以不妨加上一个常数 $k$。

不妨认为 $hash_u=k+\sum \operatorname{shift}(hash_v)$，一般 $k$ 可以取 $1$（不过我随便选了个别的数），这个过程一般在模意义下进行，可以自然溢出。其中 $\operatorname{shift}$ 可以是一个比较随机的函数，这让我们联想到生成随机数据时题目的生成器用的 Xorshift 算法。具体地，可以用下面代码进行转换 `x^=(x<<a),x^=(x>>b),x^=(x<<c);`，在变换前后异或一个随机常数可以防止被卡。

如何解决无根树？考虑把每个点当根的数都考虑进来，如果这些树的哈希值集合与另一颗树一致，那么可以认为两者同构。

这个题好像可以暴力求，但是为了通用性我们寻找一种更快的方法——换根 DP。类似的，我们把子树外的部分也就是 $hash_u-\operatorname{shift}(hash_v)$ 当作一个子节点的哈希值，加到当前树里。

最后查询同构直接用哈希表把这些值存起来就行。

时间复杂度 $O(mn)$。

## 代码

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using __gnu_pbds::gp_hash_table;
constexpr int N=51;
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
size_t shift(size_t x){
    static size_t randval=rng();
    x^=randval,x^=(x<<17),x^=(x>>7),x^=(x<<31);
    return x^randval;
}
int treenum,n;
size_t hsh[N];
vector<int>e[N];
gp_hash_table<size_t,int>mp;
void cleared(){
    for(int i=1;i<=n;i++)
        e[i].clear();
    return;
}
void readtree(){
    cleared();
    cin>>n;
    for(int i=1,fai;i<=n;i++){
        cin>>fai;
        if(!fai)
            continue;
        e[i].push_back(fai),e[fai].push_back(i);
    }
    return;
}
void dfs1(int u,int fath){
    hsh[u]=743014;
    for(auto v:e[u]){
        if(v==fath)
            continue;
        dfs1(v,u);
        hsh[u]+=shift(hsh[v]);
    }
    return;
}
void dfs2(int u,int fath){
    for(auto v:e[u]){
        if(v==fath)
            continue;
        hsh[v]+=shift(hsh[u]-shift(hsh[v]));
        dfs2(v,u);
    }
    return;
}
size_t get_hash(){
    size_t ret=743014;
    dfs1(1,0),dfs2(1,0);
    for(int i=1;i<=n;i++)
        ret+=shift(hsh[i]);
    return ret;
}
string program(){
    cin>>treenum;
    for(int id=1,hashval;id<=treenum;id++){
        readtree();
        hashval=get_hash();
        if(!mp[hashval])
            mp[hashval]=id;
        println("{}",mp[hashval]);
    }
    return"H17";
}
string H17=program();
int main(){
    return 0;
}
```
