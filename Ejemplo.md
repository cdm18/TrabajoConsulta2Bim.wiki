
  import rx.lang.scala._

object ConsultaEjemplo extends App {

  val textObs = Observable.just("ab1cx2d3b")

  textObs.map(text =>
    text.toCharArray.toStream
      .filter(_.isDigit)
      .toList
  ).subscribe(numbers =>
    println(s"The numbers are: $numbers")
  )

  val spacesObs = Observable.just(" ab1 cx2d 3b ")
    .map(text =>
      text.toCharArray.toStream
        .filter(_.isSpaceChar)
        .length
    )

  spacesObs.subscribe(spaces =>
    println(s"The number of spaces is: $spaces")
  )
