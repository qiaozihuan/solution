# 题意

一棵树，每个节点有一定数量的奶牛，每单位时间每条边限制流量，奶牛单位时间内可以移动多步，求一定时间内能到达根的最多的奶牛个数，多组询问。

# 思路

提供一个新思路。~~其实是看不懂前面题解。~~

考虑贪心，对每个点记录一个数组，第 $i$ 项表示第 $i$ 个单位时间能到父亲的奶牛个数。

发现变化最多只有子树大小个，可以使用**差分数组**记录。

这里我使用的是 `map`，考虑如何合并。

普通的合并复杂度太高，不可接受，所以要用**启发式合并**。

从左到右遍历两个 `map`，判断有多少时间这个点是满流的。

方便起见，我们从流量容量中最小的边开始做起。

每次可以直接走到这条边且最小容量大于这条边的容量的点记录奶牛的个数和，算出 `map`，然后与那些在子树中的 `map` 合并，合并完后删除其他 `map`，仅保留这条边的 `map`。

最后就是算前缀数组，询问时二分暴力，这个不再说了。

时间复杂度 $\mathcal{O}(n\log^2 n\ + q\log n)$。

# code
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n, k;
int fa[100005], c[100005], m[100005];
map<int, int> mp[100005];//每个点的差分map
vector<int>t[100005];//存树
int use[100005];//是否已经用过
int sum;
vector<int>bh;//编号
void dfs(int o){
    if(use[o]){
        bh.emplace_back(o);
        return;
    }
    sum += c[o];
    for(auto to : t[o]){
        dfs(to);
    }
    use[o] = 1;
}
pair<int, int> pre[100005];//mp[nwin[1]]的前缀（二分用）
int tot;
int nwin[100005];//i对应的map现在在哪儿（因为要启发式合并）
void merge(int i, int j, int mx){//要把mp[j]合并到mp[i],且最大值为mx
    int pr = 1;//之前一个起始点
    int v = mp[i][1] + mp[j][1];//现在的值
    auto it = mp[i].begin(), it_ = mp[j].begin();//两个指针
    int duo = 0;//=多
    while(1){
        int px = it->second;
        int py = it_->second;
        it++, it_++;
        int nwfr, data;//nowfirst&增量
        if((it->first) > (it_->first)){
            nwfr = it_->first;
            data = (it_->second);
            it--;
        }else if((it->first) == (it_->first)){
            nwfr = it_->first;
            data = (it->second) + (it_->second);
        }else{
            nwfr = it->first;
            data = (it->second);
            it_--;
        }
        //⬆哪个小先走哪个
        //⬇change
        if(v >= mx){
            duo += (nwfr - pr) * (v - mx);
            pr = nwfr;
            v += data;
        }else{
            if(duo / (nwfr - pr) >= (mx - v)){
                duo -= (mx - v) * (nwfr - pr);
                pr = nwfr;
                v += data;
            }else{
                int enman = pr + duo / (mx - v) - 1;
                int num = 0;
                for(auto &[a, b]:mp[i]){
                    if(a <= enman + 1)b = 0, num++;
                    else{
                        break;
                    }
                }
                while(num--){
                    mp[i].erase(mp[i].begin());
                }
                mp[i][1] += mx;
                mp[i][enman+1] -= mx;
                mp[i][enman+1] += v + duo % (mx - v);
                mp[i][enman+2] -= v + duo % (mx - v);
                mp[i][enman+2] += v;
                for(auto &[a, b]:mp[j]){
                    if(a > enman + 1){
                        mp[i][a] += b;
                    }
                }
                return;
            }
        }
    }
}
int get(int tim){//二分算答案
    if(tim > pre[tot].first)return pre[tot].second;
    int l = 0, r = tot, ans;
    while(l <= r){
        int mid = l+r>>1;
        if(tim <= pre[mid].first){
            r = mid - 1;
        }else{
            ans = mid;
            l = mid + 1;
        }
    }
    return pre[ans].second + (pre[ans + 1].second - pre[ans].second) / (pre[ans + 1].first - pre[ans].first) * (tim - pre[ans].first);
}
signed main(){ 
    cin >> n >> k;
    set<pair<int, int> >st;
    for(int i = 2; i <= n; i++){
        nwin[i] = i;
        scanf("%lld%lld%lld", &fa[i], &c[i], &m[i]);
        t[fa[i]].emplace_back(i);
        st.insert(make_pair(m[i], i));//按m从小到大排序
    }
    for(auto [aaa, i] : st){
        if(use[i])continue;
        sum = 0;
        bh.clear();
        dfs(i);
        if(!m[i]){
            mp[i][1] += 0;
            mp[i][1e10] += 0;
            continue;
        }
        mp[i][1] += m[i];
        mp[i][sum / m[i] + 1] -= m[i];
        mp[i][sum / m[i] + 1] += sum % m[i];
        mp[i][sum / m[i] + 2] -= sum % m[i];
        mp[i][1e10] += 0;
        for(auto to : bh){
            if(mp[nwin[i]].size() > mp[nwin[to]].size())merge(nwin[i], nwin[to], m[i]);
            else merge(nwin[to], nwin[i], m[i]), swap(nwin[i], nwin[to]);
            map<int, int> mpp;
            swap(mpp, mp[nwin[to]]);
        }
    }
    nwin[1] = nwin[t[1][0]];
    int op = 1;
    for(auto i : t[1]){//合并到root
        if(op){
            op = 0;
            continue;
        }
        if(mp[nwin[1]].size() > mp[nwin[i]].size())merge(nwin[1], nwin[i], 1e18);
        else merge(nwin[i], nwin[1], 1e18), swap(nwin[1], nwin[i]);
        map<int, int>mpp;
        swap(mpp, mp[nwin[i]]);
    }
    int pr = mp[nwin[1]][1];
    int prd = 1;
    for(auto [x, y] : mp[nwin[1]]){//预处理前缀
        if(x == 1)continue;
        pre[++tot] = make_pair(x - 1, (x - prd) * (pr));
        pre[tot].second += pre[tot - 1].second;
        pr += y;
        prd = x;
    }
    while(k--){
        int ti;
        scanf("%lld", &ti);
        printf("%lld\n", get(ti));
    }
    return 0;
}
```
