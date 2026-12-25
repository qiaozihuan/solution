首先考虑地址对齐，显然如果对齐是 $k$，当前首地址是 $p$，那么我们将会从 $\lceil \dfrac p k \rceil \times k$ 这个地址开始。所以写一个辅助函数用于计算对齐后的地址。

考虑每个操作在二分知道了对应的变量的首地址之后可以转化为对一个首地址为 0 的变量（我知道首地址为 0 很蠢）的操作，并且这是可以递归的，因此只需要存下每一个 `struct` 类型的信息并在上面操作即可。

具体，对于一个 `struct` 我们需要
- `memberList`，按顺序存放所有的成员的名称、类型（指针指向对应的类型）和首地址。
- `memberMap`，通过名称找到对应的成员。

注意到代码里的 `addresses` 数组，这其实是不必要的，只是为了复用二分函数方便实现。

对于操作 1，我们新建一个 `struct_t`，维护相应的内容，并将类名指向该对象即可。维护大小的时候，将所有成员的大小相加即可。上述大小是包含对齐所产生的空内存的大小，即 `sizeof(struct A)`。

对于操作 2，我们在变量列表上直接新开一个变量并计算地址，维护此时的尾地址。

对于操作 3，直接递归下去计算即可。

对于操作 4，每次递归下去（包括最开始找全局变量）的时候判断是否 hit 了空的内存，二分找到该地址所在的成员即可。
```cpp
#include <bits/stdc++.h>
using namespace std;
// struct.hpp
typedef unsigned long long usize_t;
struct struct_t;
extern map<string, struct_t*> globalClasses;
usize_t alignAddress(usize_t now, usize_t align) {
    return (now + align - 1) / align * align;
}
void Stringsplit(string str, const char split, vector<string>& _list) {
    istringstream iss(str);
    string token;
    while (getline(iss, token, split)) {
        _list.push_back(token);
    }
}
// struct.cpp
template <typename T>
usize_t bsearch(usize_t empl, const vector<pair<usize_t, T>>& vec) {
    usize_t l = 0, r = vec.size() - 1, mid, res;
    //	printf("l=%lld r=%lld\n",l,r);
    while (l <= r) {
        mid = (l + r) >> 1;
        if (vec[mid].first <= empl)
            res = mid, l = mid + 1;
        else
            r = mid - 1;
    }
    return res;
}
struct struct_t {
   private:
    usize_t size;
    usize_t align;
    vector<pair<struct_t*, pair<string, usize_t>>> member;
    map<string, usize_t> memberMap;
    // how to quickly find a member by address?
    vector<pair<usize_t, usize_t>> addresses;

   public:
    struct_t(usize_t gsize);
    struct_t(vector<pair<string, string>>& initList);
    usize_t getSize() const;
    usize_t getAlign() const;
    void swap(struct_t& other);
    bool isBasicType() const;
    usize_t getAddress(const vector<string>& globalMarkList, usize_t now);
    bool getAttribute(vector<string>& resolveResult, usize_t address);
};
struct_t::struct_t(usize_t gsize) {
    // basic types: byte short int long
    size = align = gsize;
}
struct_t::struct_t(vector<pair<string, string>>& initList) {
    align = 0;
    usize_t nowAddress = 0;
    member.clear();
    memberMap.clear();
    addresses.clear();
    for (auto& it : initList)
        align = max(align, globalClasses[it.first]->align);
    for (auto& it : initList) {
        memberMap[it.second] = member.size();
        usize_t thisAddress =
            alignAddress(nowAddress, globalClasses[it.first]->align);
        addresses.emplace_back(thisAddress, member.size());
        member.emplace_back(globalClasses[it.first],
                            make_pair(it.second, thisAddress));
        nowAddress = thisAddress + globalClasses[it.first]->size;
    }
    size = alignAddress(nowAddress, align);
}
usize_t struct_t::getSize() const {
    return size;
}
usize_t struct_t::getAlign() const {
    return align;
}
bool struct_t::isBasicType() const {
    return member.empty();
}
void struct_t::swap(struct_t& other) {
    if (this == &other)
        return;
    std::swap(other.size, size);
    std::swap(align, other.align);
    member.swap(other.member);
    memberMap.swap(other.memberMap);
    addresses.swap(other.addresses);
}
usize_t struct_t::getAddress(const vector<string>& globalMarkList,
                             usize_t now) {
    // the variable address is 0
    if (now == globalMarkList.size())
        return 0;
    return member[memberMap[globalMarkList[now]]].second.second +
           (member[memberMap[globalMarkList[now]]].first)
               ->getAddress(globalMarkList, now + 1);
}
bool struct_t::getAttribute(vector<string>& resolveResult, usize_t address) {
    if (isBasicType()) {
        return true;
    }
    // the variable address is 0
    usize_t index = bsearch(address, addresses);
    usize_t nextAddress = address - addresses[index].first;
    if ((member[index].first)->size <= nextAddress)
        return false;  // ERR
    resolveResult.push_back(member[index].second.first);
    if (!(member[index].first)->getAttribute(resolveResult, nextAddress))
        return false;
    return true;
}
map<string, struct_t*> globalClasses;
// main.cpp
vector<pair<usize_t, struct_t*>> globalVariables;
vector<string> varNames;
map<string, usize_t> variable;
usize_t globalAddress = 0;
vector<string> vs;
int main() {
    int n, op;
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    vector<pair<string, string>> tempVector;
    struct_t* newObject;
    string t1, t2, ss;
    globalClasses["byte"] = new struct_t(1);
    globalClasses["short"] = new struct_t(2);
    globalClasses["int"] = new struct_t(4);
    globalClasses["long"] = new struct_t(8);
    while (n--) {
        cin >> op;
        cerr << op << endl;
        if (op == 1) {
            // define a struct
            int k;
            cin >> ss >> k;
            tempVector.clear();
            while (k--) {
                cin >> t1 >> t2;
                tempVector.emplace_back(t1, t2);
            }
            globalClasses[ss] = newObject = new struct_t(tempVector);
            cout << newObject->getSize() << " " << newObject->getAlign()
                 << endl;
        }
        if (op == 2) {
            cin >> ss >> t1;
            globalAddress =
                alignAddress(globalAddress, globalClasses[ss]->getAlign());
            cout << globalAddress << endl;
            variable[t1] = globalVariables.size();
            globalVariables.emplace_back(globalAddress, globalClasses[ss]);
            varNames.emplace_back(t1);
            globalAddress = globalAddress + globalClasses[ss]->getSize();
        }
        if (op == 3) {
            cin >> ss;
            vs.clear();
            Stringsplit(ss, '.', vs);
            usize_t index = variable[vs[0]];
            usize_t ans = globalVariables[index].first +
                          globalVariables[index].second->getAddress(vs, 1);
            cout << ans << endl;
        }
        if (op == 4) {
            vs.clear();
            usize_t askAddress;
            cin >> askAddress;
            if (globalVariables.empty()) {
                cout << "ERR" << endl;
                continue;
            }
            usize_t index = bsearch(askAddress, globalVariables);
            askAddress -= globalVariables[index].first;
            if (askAddress >= globalVariables[index].second->getSize()) {
                cout << "ERR" << endl;
                continue;
            }
            bool rescode =
                globalVariables[index].second->getAttribute(vs, askAddress);
            if (!rescode)
                cout << "ERR" << endl;
            else {
                cout << varNames[index];
                for (auto& x : vs)
                    cout << "." << x;
                cout << endl;
            }
        }
    }
    for(auto[a, b]: globalClasses)
        delete b;
}
```
