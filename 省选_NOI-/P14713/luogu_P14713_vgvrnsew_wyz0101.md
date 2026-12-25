## 题目简述

有一个仓库管理系统，可以存储货物和嵌套容器。容器内可以放货物或其他容器（形成多层嵌套）。支持购买容器、出售容器、拆箱（将容器内的货物放入库存，子容器变为独立容器）、打包（用库存货物创建新容器）四种操作，以及三种查询：查询库存数量、查询包含某货物的容器数量、查询获得某货物最少需要拆开几层容器。需要正确处理所有操作并实时回答查询。

## 数据结构设计

### 容器节点结构

```cpp
struct Container {
    // 直接包含的货物及数量
    map<string, int> direct_goods;
    // 子容器列表
    vector<Container> children;
    
    // 缓存的计算结果（避免每次查询都重新计算）
    set<string> all_goods;          // 容器内所有货物名称
    map<string, int> pack_need;     // 打包该容器所需货物总数
    map<string, int> min_depth;     // 货物到最近子容器的距离
};

```
### 全局数据结构

```cpp
map<int, Container> containers;          // ID -> 容器
map<string, long long> stock;           // 散装货物库存
map<string, int> container_count;       // 包含某货物的容器数量
map<string, multiset<int>> min_depths;  // 所有容器中某货物的最小距离集合
int next_id = 1;                        // 下一个可用的容器ID
```

## 算法核心

### 1. 容器解析

输入描述如 `(apple, (banana, carrot), 3 orange)`，需要解析为树形结构：

```cpp
Container parse(vector<string>& tokens, int& pos) {
    Container container;
    if (pos < tokens.size() && tokens[pos] == "(") pos++;
    
    while (pos < tokens.size()) {
        if (tokens[pos] == ")") { pos++; break; }
        if (tokens[pos] == ",") { pos++; continue; }
        
        if (tokens[pos] == "(") {
            // 遇到子容器
            Container child = parse(tokens, pos);
            container.children.push_back(child);
        } else {
            // 解析货物：格式可能是 "10 apple" 或 "apple 10"
            int quantity = 1;
            string name;
            // 解析逻辑...
            container.direct_goods[name] += quantity;
        }
    }
    update_stats(container);  // 计算容器的统计信息
    return container;
}
```

### 2. 统计信息更新

这是最关键的函数，为容器预计算所有需要的信息：

```cpp
void update_stats(Container& container) {
    // 1. 处理直接包含的货物
    for (auto& p : container.direct_goods) {
        container.all_goods.insert(p.first);
        container.pack_need[p.first] += p.second;
        container.min_depth[p.first] = 1;  // 直接包含，距离为 1
    }
    
    // 2. 合并子容器的信息
    for (auto& child : container.children) {
        // 合并货物集合
        container.all_goods.insert(child.all_goods.begin(), child.all_goods.end());
        
        // 合并打包需求
        for (auto& p : child.pack_need) {
            container.pack_need[p.first] += p.second;
        }
        
        // 更新最小距离：子容器距离 + 1
        for (auto& p : child.min_depth) {
            int new_depth = p.second + 1;
            if (!container.min_depth.count(p.first) || new_depth < container.min_depth[p.first]) {
                container.min_depth[p.first] = new_depth;
            }
        }
    }
}
```

### 3. 全局统计维护

当容器被添加或移除时，需要更新全局统计：

```cpp
// 添加容器到全局统计
void add_to_global(Container& container) {
    for (auto& good : container.all_goods) {
        container_count[good]++;
    }
    for (auto& p : container.min_depth) {
        min_depths[p.first].insert(p.second);
    }
}

// 从全局统计中移除容器
void remove_from_global(Container& container) {
    for (auto& good : container.all_goods) {
        container_count[good]--;
        if (container_count[good] == 0) {
            container_count.erase(good);
        }
    }
    for (auto& p : container.min_depth) {
        auto& ms = min_depths[p.first];
        ms.erase(ms.find(p.second));
        if (ms.empty()) {
            min_depths.erase(p.first);
        }
    }
}
```

## 操作实现

### BUY 操作

1.  解析容器描述
2.  分配新 ID
3.  添加到容器映射
4.  更新全局统计

### SELL 操作

1.  检查 ID 有效性
2.  从全局统计中移除
3.  从容器映射中删除

### UNPACK 操作

最复杂的操作之一：
1.  验证容器 ID
2.  将直接货物加入 `stock`
3.  对每个子容器：
    -   分配新 ID
    -   作为独立容器添加
4.  更新所有统计

### PACK 操作

1.  解析容器描述
2.  检查库存是否足够
3.  如果足够，从库存扣除货物
4.  创建新容器并添加到系统

## 查询处理

### COUNT 查询
返回散装货物的库存数量。

### CONTAINS 查询
返回包含该货物的容器数量。注意：只要货物在容器内（直接或间接包含）就算。

### MIN 查询
返回获得一单位该货物需要拆开的最少容器数。特殊情况：
-   如果库存中已有该货物，答案为 0
-   如果没有任何容器包含该货物，答案为 -1

## 时间复杂度分析

设 n 为操作数，L 为描述长度，K 为货物种类数：

-   `BUY`：$O(L + K \log K)$ 解析和统计计算
-   `SELL`：$O(K \log n)$ 更新全局统计
-   `UNPACK`：$O(T + K \log n)$ T 为子容器数
-   `PACK`：$O(L + K)$ 解析和库存检查
-   查询：$O(\log n)$ 使用map查询

## 完整代码

```cpp
#include<bits/stdc++.h>
#define miao main
using namespace std;
using ll = long long;

// 容器节点结构体
struct jd{
    map<string,int> sl;       // 直接包含的货物及数量（货物名 -> 数量）
    vector<jd> z;            // 子容器列表
    map<string,int> zx;      // 货物到最近子容器的距离（货物名 -> 最小距离）
    set<string> bh;          // 容器内所有货物名称集合（包括直接和间接包含的）
    map<string,int> xq;      // 打包该容器所需的各种货物总数（货物名 -> 总数量）
};

// 全局变量
map<int,jd> ck;              // ID 到容器的映射（ck = 仓库）
map<string,ll> sh;           // 散装货物库存（sh = 散货）
map<string,int> qbh;         // 包含某货物的容器数量（qbh = 包含）
map<string,multiset<int>> qzx; // 所有容器中某货物的最小距离集合（qzx = 最小）
int mx=0;                    // 当前最大容器 ID

// 将字符串转换为小写（货物名称不区分大小写）
string low(string s){
    for(auto &c:s){
        if(isalpha(c)){
            c=tolower(c);
        }
    }
    return s;
}

// 词法分析：将容器描述字符串拆分为标记（token）
vector<string> tk(string &s){
    vector<string> t;
    int n=(int)s.size();
    for(int i=0;i<n;){
        char c=s[i];
        // 处理括号和逗号
        if(c=='('||c==')'||c==','){
            string a; a.push_back(c); t.push_back(a); i++;
        }else if(isspace(c)){
            i++;  // 跳过空白字符
        }else if(isdigit(c)){
            string a;
            while(i<n&&isdigit(s[i])){a.push_back(s[i]); i++;}
            t.push_back(a);
        }else if(isalpha(c)){
            string a;
            while(i<n&&isalpha(s[i])){a.push_back(s[i]); i++;}
            t.push_back(a);
        }else{
            i++;  // 跳过其他字符
        }
    }
    return t;
}

// 更新容器的统计信息（核心函数）
// u: 要更新统计信息的容器
void gx(jd &u){
    // 1. 处理直接包含的货物
    for(auto &p:u.sl){
        u.bh.insert(p.first);              // 添加到货物集合
        u.xq[p.first]+=p.second;           // 添加到打包需求
        // 直接包含的货物，距离为 1
        if(u.zx.find(p.first)==u.zx.end()||1<u.zx[p.first]){
            u.zx[p.first]=1;
        }
    }
    
    // 2. 处理子容器
    for(auto &v:u.z){
        // 合并货物集合
        for(auto &g:v.bh){
            u.bh.insert(g);
        }
        // 合并打包需求
        for(auto &p:v.xq){
            u.xq[p.first]+=p.second;
        }
        // 更新最小距离：子容器中的货物距离 + 1
        for(auto &p:v.zx){
            int bs=p.second+1;  // 距离加 1（多拆一层容器）
            if(u.zx.find(p.first)==u.zx.end()||bs<u.zx[p.first]){
                u.zx[p.first]=bs;
            }
        }
    }
}

// 解析容器描述，构建容器树（递归函数）
// t: 标记列表
// i: 当前位置索引（引用传递，会被修改）
jd prs(vector<string> &t,int &i){
    jd u;  // 当前容器
    
    // 跳过开头的 '('
    if(i<(int)t.size()&&t[i]=="(")i++;
    
    // 解析容器内容
    while(i<(int)t.size()){
        if(t[i]==")"){i++; break;}     // 遇到 ')' 表示容器结束
        if(t[i]==","){i++; continue;}  // 遇到 ',' 跳过
        
        // 遇到 '(' 表示子容器
        if(t[i]=="("){
            jd v=prs(t,i);  // 递归解析子容器
            u.z.push_back(v);
            continue;
        }
        
        // 解析货物：格式可能是 "10 apple" 或 "apple 10"
        int nb=1;    // 货物数量，默认为 1
        string mc;   // 货物名称
        
        // 检查是否是数字（数量在前的情况）
        if(i<(int)t.size()&&all_of(t[i].begin(),t[i].end(),[](char c){return isdigit(c);})) {
            nb=stoi(t[i]); i++;
            if(i<(int)t.size()&&all_of(t[i].begin(),t[i].end(),[](char c){return isalpha(c);})) {
                mc=t[i]; i++;
            }
        }
        // 检查是否是货物名称（名称在前的情况）
        else if(i<(int)t.size()&&all_of(t[i].begin(),t[i].end(),[](char c){return isalpha(c);})) {
            mc=t[i]; i++;
            if(i<(int)t.size()&&all_of(t[i].begin(),t[i].end(),[](char c){return isdigit(c);})) {
                nb=stoi(t[i]); i++;
            }
        }
        
        // 添加货物到容器
        if(!mc.empty()){
            u.sl[low(mc)]+=nb;  // 使用小写名称
        }
    }
    
    // 计算容器的统计信息
    gx(u);
    return u;
}

// 将容器添加到全局统计
// u: 要添加的容器
void zj(jd &u){
    // 更新包含该货物的容器数量
    for(auto &g:u.bh){
        qbh[g]++;
    }
    // 更新距离集合
    for(auto &p:u.zx){
        qzx[p.first].insert(p.second);
    }
}

// 从全局统计中移除容器
// u: 要移除的容器
void sc(jd &u){
    // 减少包含该货物的容器数量
    for(auto &g:u.bh){
        auto it=qbh.find(g);
        if(it!=qbh.end()){
            it->second--;
            if(it->second==0){
                // 容器数量为 0 时，保留条目但不删除（查询时会返回 0）
            }
        }
    }
    // 从距离集合中移除
    for(auto &p:u.zx){
        auto it=qzx.find(p.first);
        if(it!=qzx.end()){
            auto jt=it->second.find(p.second);
            if(jt!=it->second.end()){
                it->second.erase(jt);
            }
        }
    }
}

int miao(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    string line;
    
    // 逐行处理输入
    while(getline(cin,line)){
        if(line.empty())continue;
        
        stringstream ss(line);
        string cmd; ss>>cmd;
        if(cmd.empty())continue;
        
        // 处理查询（以 '?' 开头）
        if(cmd[0]=='?'){
            string ty,gd; ss>>ty>>gd; 
            gd=low(gd);  // 转换为小写
            
            if(ty=="COUNT"){
                // COUNT 查询：返回散装货物的数量
                cout<<(sh.count(gd)?sh[gd]:0)<<"\n";
            }else if(ty=="CONTAINS"){
                // CONTAINS 查询：返回包含该货物的容器数量
                cout<<(qbh.count(gd)?qbh[gd]:0)<<"\n";
            }else if(ty=="MIN"){
                // MIN 查询：返回获得一单位该货物需要拆开的最少容器数
                // 特殊情况：如果库存中已有该货物，答案为 0
                if(sh.count(gd)&&sh[gd]>0){
                    cout<<"0\n";
                }else{
                    // 否则返回最小距离，如果没有则返回 -1
                    if(qzx.count(gd)==0||qzx[gd].empty()){
                        cout<<"-1\n";
                    }else{
                        cout<<*qzx[gd].begin()<<"\n";
                    }
                }
            }
        }
        // 处理 BUY 操作：购买一个新容器
        else if(cmd=="BUY"){
            string rest; getline(ss,rest);
            vector<string> t=tk(rest);  // 词法分析
            int idx=0;
            jd u=prs(t,idx);  // 解析容器描述
            
            mx++;  // 分配新 ID
            ck[mx]=u;  // 添加到容器映射
            zj(ck[mx]);  // 更新全局统计
            cout<<"OK\n";
        }
        // 处理 SELL 操作：出售一个容器
        else if(cmd=="SELL"){
            int id; ss>>id;
            if(ck.find(id)!=ck.end()){
                sc(ck[id]);  // 从全局统计中移除
                ck.erase(id);  // 从容器映射中删除
                cout<<"OK\n";
            }else{
                cout<<"DISCARD\n";  // ID 无效
            }
        }
        // 处理 UNPACK 操作：拆开一个容器
        else if(cmd=="UNPACK"){
            int id; ss>>id;
            if(ck.find(id)==ck.end()){
                cout<<"DISCARD\n";  // ID 无效
            }else{
                jd u=ck[id];
                sc(u);  // 从全局统计中移除该容器
                ck.erase(id);
                
                // 1. 将直接货物加入库存
                for(auto &p:u.sl){
                    sh[p.first]+=p.second;
                }
                
                // 2. 将子容器作为独立容器添加
                int cnt=0;
                for(auto &c:u.z){
                    mx++;
                    ck[mx]=c;
                    zj(ck[mx]);
                    cnt++;
                }
                
                cout<<"OK";
                // 输出添加的容器数量信息
                if(cnt==0)cout<<", No containers added.\n";
                else if(cnt==1)cout<<", 1 container added.\n";
                else cout<<", "<<cnt<<" containers added.\n";
            }
        }
        // 处理 PACK 操作：用库存货物打包成一个新容器
        else if(cmd=="PACK"){
            string rest; getline(ss,rest);
            vector<string> t=tk(rest);  // 词法分析
            int idx=0;
            jd u=prs(t,idx);  // 解析要打包的容器描述
            
            // 检查库存是否足够
            bool ok=true;
            for(auto &p:u.xq){
                if(sh[p.first]<p.second){ok=false; break;}
            }
            
            if(!ok){
                cout<<"DISCARD\n";  // 库存不足
            }else{
                // 从库存中扣除货物
                for(auto &p:u.xq)sh[p.first]-=p.second;
                
                mx++;  // 分配新 ID
                ck[mx]=u;  // 添加到容器映射
                zj(ck[mx]);  // 更新全局统计
                cout<<"OK\n";
            }
        }
    }
    return 0;;;;;;
}
```
