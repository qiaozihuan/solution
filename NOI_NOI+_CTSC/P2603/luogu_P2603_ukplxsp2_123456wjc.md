### 题意简述

现在有一组向量 $P$ 和若干组向量 $Q_i$。可以对 $Q_i$ 中的每一个元素同时做若干次作平移、绕原点旋转、放缩和沿横轴对称翻转四种操作。然后对于每个 $i$ 计算 $Q_i$ 作为子串在 $P$ 中出现了多少次。

### 做法简析

这个问题最大的挑战在于 $Q_i$ 可以任意变换，因此我们需要找到变换中的不变量去做匹配。

首先解决掉翻转变换。对每个 $Q_i$ 创建一个翻转了的副本。之后就不需要考虑翻转了。

我们将序列中的相邻两项做差建成向量，得到一个新向量序列。此时，该序列相邻两项的比值在变换中不变。因此，对 $Q_i,P$ 中每一对相邻差分向量构造向量比值的序列，这个序列就可以用来匹配了。当然，可以考虑放在极坐标系中计算比例，记录夹角和模长之比也可，但是需要小心浮点精度。

然后上 AC 自动机匹配即可。

### code

:::info[极坐标系]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e6+10;
const double Pi=3.1415926535897932384626433832795028841;
const int theta=1e6;
struct node{
    int angle;//保证严格弱序，映射整数
    int radio;
};
bool operator<(node a,node b){
    if(a.angle==b.angle) return a.radio<b.radio;
    return a.angle<b.angle;
}
map<node,int> nxt[N];//map 存储 Trie 树
int fail[N];
vector<pair<int,int>> vec; //原始序列
vector<node> a; //构造的夹角-比例序列
queue<int> q;
int ans[N];//答案
int pos[N];//模式串对应的自动机状态
int rd[N];//入度
int top=1;
int norm(pair<int,int> x1){//模长
    return x1.first*x1.first+x1.second*x1.second;
}
pair<int,int> diff(pair<int,int> x1,pair<int,int> x2){
    int x=x1.first-x2.first;
    int y=x1.second-x2.second;
    return {x,y};
}
node attr(pair<int,int> x1,pair<int,int> x2){
    double tan=atan2(x1.second,x1.first) - atan2(x2.second,x2.first);
    if(tan<0) tan+=2*Pi;//统一值域到[0,2pi)
    return {tan*theta,norm(x1)*theta/norm(x2)};
}
void insert(int i){
    a.clear();
    for(int i=0;i<vec.size()-2;i++){
        a.push_back(attr(diff(vec[i+1],vec[i]),diff(vec[i+2],vec[i+1])));
    }
    int cur=1;
    for(auto i:a){
        if(nxt[cur].find(i)==nxt[cur].end()) nxt[cur][i]=++top;
        cur=nxt[cur][i];
    }
    pos[i]=cur;
}
void build(){//构造fail树指针
    q.push(1);
    fail[1]=1;
    while(!q.empty()){
        int p=q.front();
        q.pop();
        for(pair<node,int> i:nxt[p]){
            if(p==1) fail[i.second]=1;
            else{
                int cur=fail[p];
                while(cur!=1 && nxt[cur].find(i.first) == nxt[cur].end()) cur=fail[cur];
                if(nxt[cur].find(i.first)!=nxt[cur].end()) cur=nxt[cur][i.first];
                fail[i.second]=cur;
            }
            rd[fail[i.second]]++;
            q.push(i.second);
        }
    }
    return;
}
void topo(){//自底向上更新答案
    for(int i=1;i<=top;i++){
        if(!rd[i]) q.push(i);
    }
    while(!q.empty()){
        int p=q.front();
        q.pop();
        if(p==1) break;
        ans[fail[p]]+=ans[p];
        if(!--rd[fail[p]]) q.push(fail[p]);
    }
    return;
}
int main(){
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        vec.clear();
        int k;
        cin>>k;
        for(int j=1;j<=k;j++){
            int l,r;
            cin>>l>>r;
            vec.push_back({l,r});
        }
        insert(i);
        for(auto &i:vec){
        	i.second*=-1;
		}
		insert(i+m);//副本
    }
    build();
    vec.clear();
    for(int i=1;i<=n;i++){
        int l,r;
        cin>>l>>r;
        vec.push_back({l,r});
    }
    a.clear();
    for(int i=0;i<vec.size()-2;i++){
        a.push_back(attr(diff(vec[i+1],vec[i]),diff(vec[i+2],vec[i+1])));
    }
    int j=1;
    for(auto i:a){
        while(j!=1 && nxt[j].find(i)==nxt[j].end()) j=fail[j];
        if(nxt[j].find(i)!=nxt[j].end()) j=nxt[j][i];
        ans[j]++;
    }
    topo();
    for(int i=1;i<=m;i++){
        if(pos[i]==1) cout<<n-1;//空序列比较特殊，因为匹配结果会少，原因在于匹配部分的写法
        else if(pos[i]==pos[i+m]) cout<<ans[pos[i]];//副本不变不考虑
        else cout<<ans[pos[i]]+ans[pos[i+m]];
        cout<<'\n';
    }
}
```
:::

:::info[有理运算]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e6+10;
struct rational{
    long long a,b;
};
rational reduce(rational a){
    if(a.b<0) a.a*=-1,a.b*=-1;
    int k=__gcd(a.a,a.b);
    return {a.a/k,a.b/k};
}
rational operator +(rational a,rational b){
    int k=__gcd(a.b,b.b);
    a.a*=b.b/k;
    a.b*=b.b/k;
    b.a*=a.b/k;
    b.b*=a.b/k;
    return reduce({a.a+b.a,a.b});
}
rational operator -(rational a,rational b){
    b.a*=-1;
    return a+b;
}
rational operator *(rational a,rational b){
    return reduce({a.a*b.a,a.b*b.b});
}
bool operator <(rational a,rational b){
    return a.a*b.b<b.a*a.b;
}
bool operator ==(rational a,rational b){
    a=reduce(a);
    b=reduce(b);
    return a.a==b.a && a.b==b.b;
}
struct node{
    rational real;
    rational imag;
};
bool operator<(node a,node b){
    if(a.real==b.real) return a.imag<b.imag;
    return a.real<b.real;
}
bool operator==(node a,node b){
    return a.real==b.real && a.imag==b.imag; 
}
map<node,int> nxt[N];
int fail[N];
vector<pair<int,int>> vec;
vector<node> a;
queue<int> q;
int ans[N];
int pos[N];
int rd[N];
int top=1;
pair<int,int> diff(pair<int,int> x1,pair<int,int> x2){
    int x=x1.first-x2.first;
    int y=x1.second-x2.second;
    return {x,y};
}
node attr(pair<int,int> x1,pair<int,int> x2){
    int k=x2.first*x2.first+x2.second*x2.second;
    return {{x1.first*x2.first+x1.second*x2.second,k},{x1.second*x2.first-x1.first*x2.second,k}};
}
void insert(int i){
    a.clear();
    for(int i=0;i<vec.size()-2;i++){
        a.push_back(attr(diff(vec[i+1],vec[i]),diff(vec[i+2],vec[i+1])));
    }
    int cur=1;
    for(auto i:a){
        if(nxt[cur].find(i)==nxt[cur].end()) nxt[cur][i]=++top;
        cur=nxt[cur][i];
    }
    pos[i]=cur;
}
void build(){
    q.push(1);
    fail[1]=1;
    while(!q.empty()){
        int p=q.front();
        q.pop();
        for(pair<node,int> i:nxt[p]){
            if(p==1) fail[i.second]=1;
            else{
                int cur=fail[p];
                while(cur!=1 && nxt[cur].find(i.first) == nxt[cur].end()) cur=fail[cur];
                if(nxt[cur].find(i.first)!=nxt[cur].end()) cur=nxt[cur][i.first];
                fail[i.second]=cur;
            }
            rd[fail[i.second]]++;
            q.push(i.second);
        }
    }
    return;
}
void topo(){
    for(int i=1;i<=top;i++){
        if(!rd[i]) q.push(i);
    }
    while(!q.empty()){
        int p=q.front();
        q.pop();
        if(p==1) break;
        ans[fail[p]]+=ans[p];
        if(!--rd[fail[p]]) q.push(fail[p]);
    }
    return;
}
int main(){
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        vec.clear();
        int k;
        cin>>k;
        //assert(k!=1);
        for(int j=1;j<=k;j++){
            int l,r;
            cin>>l>>r;
            vec.push_back({l,r});
        }
        insert(i);
        for(auto &i:vec){
        	i.second*=-1;
		}
		insert(i+m);
    }
    build();
    vec.clear();
    for(int i=1;i<=n;i++){
        int l,r;
        cin>>l>>r;
        vec.push_back({l,r});
    }
    a.clear();
    for(int i=0;i<vec.size()-2;i++){
        a.push_back(attr(diff(vec[i+1],vec[i]),diff(vec[i+2],vec[i+1])));
    }
    int j=1;
    for(auto i:a){
        while(j!=1 && nxt[j].find(i)==nxt[j].end()) j=fail[j];
        if(nxt[j].find(i)!=nxt[j].end()) j=nxt[j][i];
        ans[j]++;
    }
    topo();
    for(int i=1;i<=m;i++){
        if(pos[i]==1) cout<<n-1;
        else if(pos[i]==pos[i+m]) cout<<ans[pos[i]];
        else cout<<ans[pos[i]]+ans[pos[i+m]];
        cout<<'\n';
    }
}
```
:::
