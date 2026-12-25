挺抽象的一题（但是比 lock 正常）。

先放代码（考场代码，有改动，不必要的内容删除了）：

```cpp
#include <map>
#include <string>
typedef long long ll;
using std::cin;
using std::string;

template <typename T>
inline T max(T a, T b){return (a>b)?a:b;}
template <typename T>
inline T min(T a, T b){return (a<b)?a:b;}

template <typename T>
void _write(T x){
    if (x < 10){
        putchar(x|'0'); return;
    }
    _write(x/10), putchar(x%10|'0');
}

template <typename T>
inline void write(T x, char ch=' '){_write(x), putchar(ch);}
template <typename T>
inline void writeln(T x){_write(x), putchar('\n');}

inline ll rnd(ll x, ll y){return (x+y-1)/y*y;} // 向上取整到 y 的倍数

// Operation I

struct Child{
    ll beginPos;
    int tid;
};

struct Struct{
    ll size, align;
    std::map<string, Child> children;
} st[147];
int cnt = 4;
std::map<string, int> structs; // Name -> Id

void addType(){
    string s; int k; cin >> s >> k;
    Struct &cur = st[cnt];
    for (; k; --k){
        string type, name; cin >> type >> name;
        int tid = structs[type];
        ll size = st[tid].size, align = st[tid].align;
        cur.size = rnd(cur.size, align);
        cur.align = max(cur.align, align);
        cur.children[name] = {cur.size, tid};
        cur.size += size;
    }
    cur.size = rnd(cur.size, cur.align);
    structs[s] = cnt; ++cnt;
    write(cur.size), writeln(cur.align);
}

// Operation 2

struct Variable{
    int tid;
    ll beginPos;
};
std::map<string, Variable> var;
ll curSize;

void addVariable(){
    string t, n; cin >> t >> n;
    int tid = structs[t];
    curSize = rnd(curSize, st[tid].align);
    var[n] = {tid, curSize};
    writeln(curSize);
    curSize += st[tid].size;
}

// Operation 3

inline void split(string s, std::vector<string> &v){
    int pos;
    while ((pos=s.find('.')) != -1)
        v.push_back(s.substr(0, pos)), s = s.substr(pos+1, s.size()-pos-1);
    v.push_back(s);
}

void getElement(){
    string s; cin >> s;
    std::vector<string> v;
    split(s, v);
    int tid = var[v[0]].tid; ll addr = var[v[0]].beginPos;
    v.erase(v.begin());
    for (const string &sub : v){
        Child ch = st[tid].children[sub];
        tid = ch.tid, addr += ch.beginPos;
    }
    writeln(addr);
}

// Operation 4

inline void output(const string &s){fputs(s.c_str(), stdout);}

void getAddress(){
    ll addr; cin >> addr;
    ll beginPos = 0; int tid = -1;
    string name;
    std::vector<string> v;
    for (const auto &it : var){
        ll pos = it.second.beginPos;
        if (pos <= addr && pos >= beginPos)
            beginPos = pos, tid = it.second.tid, name = it.first;
    }
    if (tid == -1 || addr-beginPos >= st[tid].size){
        puts("ERR"); return;
    }
    string vname = name;
    while (!st[tid].children.empty()){
        addr -= beginPos, beginPos = 0;
        int nid = -1;
        for (const auto &it : st[tid].children){
            ll pos = it.second.beginPos;
            if (pos <= addr && pos >= beginPos)
                beginPos = pos, nid = it.second.tid, name = it.first;
        }
        if (nid == -1 || addr-beginPos >= st[nid].size){
            puts("ERR"); return;
        }
        v.push_back(name); tid = nid;
    }
    output(vname);
    for (string s : v) putchar('.'), output(s);
    putchar('\n');
}

int main(){
    st[0].size = st[0].align = 1; structs["byte"] = 0;
    st[1].size = st[1].align = 2; structs["short"] = 1;
    st[2].size = st[2].align = 4; structs["int"] = 2;
    st[3].size = st[3].align = 8; structs["long"] = 3;
    int n; cin >> n;
    for (; n; --n){
        int op; cin >> op;
        switch (op){
            case 1: addType(); break;
            case 2: addVariable(); break;
            case 3: getElement(); break;
            case 4: getAddress(); break;
            default: puts("WJX AK IOI");
        }
    }
    return 0;
}
```

大致解释一下。

# 操作 1
`tid` 即类型 id，防止 map 复制导致内存爆炸。

照着题意模拟就行。

对于四个基本类型可以按照类似 Python 的方式把它们当成没有成员的结构体就行（像某知名 OOP 语言一样泛型不能放基本类型太野蛮了）。

# 操作 2
还是照着模拟。

实际上 `Variable` 和 `Child` 两个结构体是可以合并的，比如某些面向对象语言里变量只能定义在类里，这个时候就不存在全局变量的概念，所有变量都是类的成员。但是考场代码懒得改了。

# 操作 3
首先写个 `split` 函数分割，然后一直循环就行。

# 操作 4
最恶心的一个。

因为 map 是按 key 排序，所以我选了一种暴力的方法：每次遍历整个 map，取小于等于当前地址的最大起始地址，如果两个地址的差大于结构体大小就是 `ERR`。

然后把 `addr` 减去起始地址再循环下去，直到当前结构体没有成员为止。
