考虑所有的三元组 $(x, y, z)$ 使得 $x\le y\le z$ 且 $x+y+z\equiv0\pmod M$。这样的三元组很棒，删掉任意一个或者打乱都可以复原，而且当 $M=4300$ 时，这样的三元组有 $3083817$ 个。

然后把要传的数字的看成三元组的字典序，随便实现一下就行了。

``` cpp
#include <vector>
#include <algorithm>
int setup(int);
std::vector<int> encode(int);
int decode(int,int);

int mm;

std::vector<std::vector<int> > xs, ys;

int setup(int m) {
    for(int i(0); i<m; i++) {
        for(int j(i); j<m; j++) {
            if((m-i-j+m)%m<j) continue;
            std::vector<int> x({i, j, (m-i-j+m)%m});
            xs.push_back(x);
        }
    }
    ys=std::vector<std::vector<int> >(m, std::vector<int>(m, 0));
    for(int i(0); i<xs.size(); i++) {
        ys[xs[i][0]][xs[i][1]]=i;
    }
    mm=m;
    return xs.size();
}

std::vector<int> encode(int x) {
    return xs[x];
}

int decode(int a, int b) {
    std::vector<int> x;
    x.push_back(a), x.push_back(b);
    x.push_back((mm-a-b+mm)%mm);
    std::sort(x.begin(), x.end());
    return ys[x[0]][x[1]];
}
```
