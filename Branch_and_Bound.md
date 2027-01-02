# 核心思想            
## 基本操作                  
分支：将一个子问题划分为若干更小的子问题。        
定界：为每个子问题计算一个界值，用以判断该子树是否值得继续搜索。        

## 剪枝条件           
1. 不可行：该子问题没有可行解。            
2. 最优性已确定：该子问题的最优解就是原问题的最优解。
3. 值支配：该子问题的界值不优于当前已知的全局最优解。            


# 0-1背包         
## 问题描述                  
给定`n`件物品，每件有重量`wi`、价值`vi`，背包容量C。目标是选择子集使总价值最大且总重量不超过C。            
## 算法思想                
将所有物品按单位重量价值`vi / wi`从大到小排序。排序后，贪心填充剩余容量时只需顺序扫描，上界计算效率最高。                    

### 上界函数（限界函数）   
上界函数是分支限界法的效率核心。对于当前节点（已决策前`k`件物品，当前价值`profit`，当前重量`weight`），计算上界：
1. 从第`k + 1`件物品开始，依次尝试完整装入，累加价值和重量。
2. 遇到第一件装不下的物品时，用单位价值乘以剩余容量，将“部分装入”的价值计入上界。
3. 返回累加值作为该节点的上界。
```c
int bound(Node u){
    if (u.weight > capacity) return 0;
    int val = u.profit;
    int w =u.weight;
    int j = u.level;
    while (j < n && w + weights[j] <= capacity){
        w += weights[j];
        val += values[j];
        j++;
    }
    if (j < n){
        val += (capacity - w) * values[j] / (double)weighjts[j];
        return val;
    }
}        
```
这个上界本质是分数背包松弛的最优值，所以一定不小于原0-1背包子问题的真实最优值。          

### 两种搜索策略                  
· 队列式(FIFO)分支限界法：活结点用普通队列存储，按先进先出顺序扩展。实现简单，内存占用可控，但可能扩展较多无用节点。              
· 优先队列式(LC)分支限界法：活结点用优先队列（最大堆）存储，每次取出上界最大的节点扩展。能更快找到最优解并触发剪枝，但需要存储更多节点信息。          

### 剪枝规则              
扩展当前节点时，生成两个子节点：
· 左儿子（装入当前物品）：若装入后重量不超过容量，则可行。计算其价值与上界，若上界 > 当前最优值，加入活结点表。        
· 右儿子（不装当前物品）：一定可行。计算其上界，若上界 > 当前最优值，加入活结点表；否则剪枝。          
到达的叶子节点时，若其价值大于当前最优值，更新最优值和最优解向量。            

## 代码实现      
队列式（FIFO）
```c
#include <iostream>
#include <vector>
#include <queue>
#include <algorithm>
#include <fstream>
#include <string>

using namespace std;
using namespace std::chrono;

struct Item {
    int weight, value;
    double ratio;
};

struct Node {
    int level;      // 当前处理到的物品索引
    int weight;     // 当前重量
    int value;      // 当前价值
    double bound;   // 价值上界
};

int n, W;
vector<Item> items;

// 计算限界上界：当前节点继续向下搜索的最乐观价值
double getBound(int level, int current_weight, int current_value) {
    double total = current_value;
    int rem_w = W - current_weight;
    for (int i = level; i < n; i++) {
        if (items[i].weight <= rem_w) {
            rem_w -= items[i].weight;
            total += items[i].value;
        } else {
            total += (double)rem_w / items[i].weight * items[i].value;
            break;
        }
    }
    return total;
}

bool cmpRatio(const Item& a, const Item& b) {
    return a.ratio > b.ratio;
}

int main() {
    string filename;
    cout << "请输入 0-1背包(分支限界) 数据文件名: ";
    cin >> filename;

    ifstream infile(filename);
    if (!infile) {
        cerr << "无法打开文件: " << filename << endl;
        system("pause");
        return 1;
    }

    infile >> n >> W;
    items.resize(n);
    for (int i = 0; i < n; i++) {
        infile >> items[i].weight >> items[i].value;
        items[i].ratio = (double)items[i].value / items[i].weight;
    }
    infile.close();

    sort(items.begin(), items.end(), cmpRatio);

    // 队列式分支限界法：使用普通队列（FIFO）
    queue<Node> q;
    int max_value = 0;

    // 根节点入队
    Node root;
    root.level = 0;
    root.weight = 0;
    root.value = 0;
    root.bound = getBound(0, 0, 0);
    q.push(root);

    while (!q.empty()) {
        Node u = q.front();
        q.pop();

        // 如果当前节点的上界不大于已知最优解，剪枝跳过
        if (u.bound <= max_value) continue;

        // 如果到达叶子节点，更新最大价值
        if (u.level == n) {
            if (u.value > max_value) max_value = u.value;
            continue;
        }

        // 左分支：选第 u.level 个物品
        if (u.weight + items[u.level].weight <= W) {
            Node left;
            left.level = u.level + 1;
            left.weight = u.weight + items[u.level].weight;
            left.value = u.value + items[u.level].value;
            left.bound = getBound(left.level, left.weight, left.value);
            if (left.bound > max_value) q.push(left);
        }

        // 右分支：不选第 u.level 个物品
        Node right;
        right.level = u.level + 1;
        right.weight = u.weight;
        right.value = u.value;
        right.bound = getBound(right.level, right.weight, right.value);
        if (right.bound > max_value) q.push(right);
    }

    ofstream outfile("output_q1_fifo.txt");
    outfile << max_value << endl;
    outfile.close();

    cout << "计算完成，最大价值: " << max_value << "，已输出至 output_q1_fifo.txt" << endl;
    system("pause");
    return 0;
}
```

优先队列式（LC）
```c
struct Item {
    int weight, value;
    double ratio;
};

struct Node {
    int level;      // 当前处理到的物品索引
    int weight;     // 当前重量
    int value;      // 当前价值
    double bound;   // 价值上界

    // 重载<运载符，按 bound 从大到小（大顶堆）
    bool operator<(const Node& other) const {
        return bound < other.bound;
    }
};

int n, W;
vector<Item> items;

// 计算限界上界：当前节点继续向下搜索的最乐观价值
double getBound(int level, int current_weight, int current_value) {
    double total = current_value;
    int rem_w = W - current_weight;
    for (int i = level; i < n; i++) {
        if (items[i].weight <= rem_w) {
            rem_w -= items[i].weight;
            total += items[i].value;
        } else {
            total += (double)rem_w / items[i].weight * items[i].value;
            break;
        }
    }
    return total;
}

bool cmpRatio(const Item& a, const Item& b) {
    return a.ratio > b.ratio;
}

int main() {
    sort(items.begin(), items.end(), cmpRatio);

    priority_queue<Node> pq;
    int max_value = 0;

    // 根节点入队
    Node root;
    root.level = 0;
    root.weight = 0;
    root.value = 0;
    root.bound = getBound(0, 0, 0);
    pq.push(root);

    while (!pq.empty()) {
        Node u = pq.top();
        pq.pop();

        // 如果当前节点的上界不大于已知最优解，剪枝跳过
        if (u.bound <= max_value) continue;
        // 如果到达叶子节点，更新最大价值
        if (u.level == n) {
            if (u.value > max_value) max_value = u.value;
            continue;
        }
        // 否则扩展左右子节点
        // 左分支：选第 u.level 个物品
        if (u.weight + items[u.level].weight <= W) {
            Node left;
            left.level = u.level + 1;
            left.weight = u.weight + items[u.level].weight;
            left.value = u.value + items[u.level].value;
            left.bound = getBound(left.level, left.weight, left.value);
            if (left.bound > max_value) pq.push(left);
        }

        // 右分支：不选第 u.level 个物品
        Node right;
        right.level = u.level + 1;
        right.weight = u.weight;
        right.value = u.value;
        right.bound = getBound(right.level, right.weight, right.value);
        if (right.bound > max_value) pq.push(right);
    }

    return 0;
}
```

## 两艘船的装载问题            
本质特殊的0-1背包，重量即价值。            


# 旅行售货员TSP问题                
## 问题描述                    
某售货员要到若干城市去推销商品，已知各城市之间的路程（旅费），他要选定一条从驻地出发，经过每个城市一遍，最后回到驻地的路线，使总的路程（总旅费）最小。                    

## 算法思想                    
1. 初始化：创建一个最小堆表示活结点优先队列。堆中每个结点的子树费用的下界lcost值是优先队列的优先级。                
2. 节点扩展：                
   · 叶节点：如果该叶结点相应一条可行回路且费用小于当前最小费用，则将该叶结点插入到优先队列中，否则舍去该叶结点。                
   · 更上层节点：对于当前扩展结点的每一个可行儿子结点，计算出其前缀(x[0:s]，x[i])的费用cc和相应的下界lcost。当lcost<bestc时，将这个可行儿子结点插入到活结点优先队列中。下界/优先级： lcost=cc+sum(minout)。            
3. 循环终止条件：排列树的一个叶结点成为当前扩展结点。                
        
算法结束时：第一条到达叶子结点的即为最优解，此时该叶结点所相应的回路的费用等于cc和lcost的值，且剩余的活结点的lcost值不小于已找到的回路的费用。                                            

               

















