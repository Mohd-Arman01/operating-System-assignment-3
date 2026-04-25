def fifo(pages, frames):
    memory = []
    faults = 0
    index = 0

    for page in pages:
        if page not in memory:
            faults += 1
            if len(memory) < frames:
                memory.append(page)
            else:
                memory[index] = page
                index = (index + 1) % frames
    return faults


def lru(pages, frames):
    memory = []
    faults = 0

    for page in pages:
        if page not in memory:
            faults += 1
            if len(memory) < frames:
                memory.append(page)
            else:
                least = min(memory, key=lambda x: pages[:pages.index(page)].count(x))
                memory[memory.index(least)] = page
    return faults


def optimal(pages, frames):
    memory = []
    faults = 0

    for i in range(len(pages)):
        page = pages[i]

        if page not in memory:
            faults += 1

            if len(memory) < frames:
                memory.append(page)
            else:
                future = pages[i + 1:]
                replace_index = -1
                farthest = -1

                for j in range(len(memory)):
                    if memory[j] not in future:
                        replace_index = j
                        break
                    else:
                        idx = future.index(memory[j])
                        if idx > farthest:
                            farthest = idx
                            replace_index = j

                memory[replace_index] = page

    return faults


def mru(pages, frames):
    memory = []
    faults = 0
    recent = []

    for page in pages:
        if page in memory:
            recent.append(page)
        else:
            faults += 1

            if len(memory) < frames:
                memory.append(page)
            else:
                mru_page = recent[-1]
                idx = memory.index(mru_page)
                memory[idx] = page

            recent.append(page)

    return faults


frames = int(input("Enter number of frames: "))
pages = list(map(int, input("Enter page reference string: ").split()))

print("\nResults:")
print("FIFO Faults =", fifo(pages, frames))
print("LRU Faults =", lru(pages, frames))
print("Optimal Faults =", optimal(pages, frames))
print("MRU Faults =", mru(pages, frames))
