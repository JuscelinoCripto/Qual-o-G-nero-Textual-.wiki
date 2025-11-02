function sugerirGenero() {
  const leitor = document.getElementById('leitor').value;
  const objetivo = document.getElementById('objetivo').value;
  const contexto = document.getElementById('contexto').value;

  let sugestao = '';
  
  if (objetivo === 'informar' && contexto === 'academico') {
    sugestao = 'Artigo científico';
  } else if (objetivo === 'convencer' && contexto === 'rede_social') {
    sugestao = 'Texto opinativo';
  } else if (objetivo === 'entreter' && leitor === 'crianca') {
    sugestao = 'História infantil';
  } else if (objetivo === 'instruir' && contexto === 'profissional') {
    sugestao = 'Manual técnico';
  } else {
    sugestao = 'Texto expositivo';
  }

  document.getElementById('resultado').innerHTML = `<strong>Sugestão:</strong> ${sugestao}<br><em>Esse gênero é adequado para seu público e objetivo.</em>`;
}