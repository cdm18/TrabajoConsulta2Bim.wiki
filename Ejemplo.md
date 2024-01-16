object ConsultaEjemplo {
  @main
  def findNumbers(): Unit = {
    val text = "ab1cx2d3b"
    val numbers = text.toCharArray.toStream
      .filter(c => c.isDigit)
      .toList
    println(s"The numbers in the string are (in a list) : ${numbers}")
  }

  


}