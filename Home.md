The filter in Java.

`  public interface Predicate<T> {
    boolean apply(T type);
  }

  public static <T> Collection<T> filter(Collection<T> col, Predicate<T> predicate) {
    Collection<T> result = new ArrayList<T>();
    for (T element : col) {
      if (predicate.apply(element)) {
        result.add(element);
      }
    }
    return result;
  }`


Example 

  private MenuSet findMenuHaveOrderFist(List<MenuSet> menuSets) {
    List<MenuSet> menuResult = new ArrayList<>();
    Predicate<MenuSet> validMenuSet = new Predicate<MenuSet>() {
      public boolean apply(MenuSet menuSet) {
        return menuSet.getOrder() == 0;
      }
    };

    Collection<MenuSet> result = filter(menuSets, validMenuSet);

    if (result == null) {
      return null;
    }

    menuResult = (List<MenuSet>) result;

    return menuResult.get(0);
  }

